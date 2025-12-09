# Microsoft-OpenAI-Hackimport os
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential
from azure.ai.agents.models import MessageRole, FilePurpose, FunctionTool, FileSearchTool, ToolSet
from dotenv import load_dotenv
from azure.ai.agents.models import McpTool, ToolApproval, ThreadRun, RequiredMcpToolCall, RunHandler
import time
from typing import Any

load_dotenv(override=True)

project_client = AIProjectClient(
    endpoint=os.environ["PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential()
)


# Upload file and create vector store
# file = project_client.agents.files.upload(file_path=r"C:\Users\demouser\Downloads\contoso-stores", purpose=FilePurpose.AGENTS)
# vector_store = project_client.agents.vector_stores.create_and_poll(file_ids=[file.id], name="my_vectorstore")
def upload_folder(folder_path):
    file_ids = []
    for root, dirs, files in os.walk(folder_path):
        for fname in files:
            path = os.path.join(root, fname)
            try:
                print(f"Uploading {path}...")
                uploaded = project_client.agents.files.upload(file_path=path, purpose=FilePurpose.AGENTS)
                file_ids.append(uploaded.id)
                print(f"Uploaded {fname} -> id {uploaded.id}")
            except Exception as e:
                print(f"Failed to upload {path}: {e}")
    return file_ids

folder_path = r"C:\Users\demouser\Downloads\contoso-stores"
file_ids = upload_folder(folder_path)

if not file_ids:
    print("No files were uploaded. Continuing without vector store.")
    vector_store = None
else:
    vector_store = project_client.agents.vector_stores.create_and_poll(file_ids=file_ids, name="my_vectorstore")
    print(f"Created vector store with files: {file_ids}")

# def calculate_pizza_slices(number_of_people:int, appetite_level:str) -> int:
#     if appetite_level.lower() == 'low':
#         return 2*number_of_people
#     elif appetite_level.lower() == 'medium':
#         return 3*number_of_people
#     elif appetite_level.lower() == 'high':
#         return 4*number_of_people
#     else: 
#         return 3*number_of_people

def calculate_pizza_slices(people_count: int, appetite_level: str = "normal") -> str:
    """
    Calculate the number and size of pizzas needed for a group of people.

    Args:
        people_count (int): Number of people who will be eating
        appetite_level (str): Appetite level - "light", "normal", or "heavy" (default: "normal")

    Returns:
        str: Recommendation for pizza size and quantity
    """
    print(f"[TOOL CALLED] Calculating pizza for {people_count} people with {appetite_level} appetite.")
    if people_count <= 0:
        return "Please provide a valid number of people (greater than 0)."

    # Base calculations assuming normal appetite
    # Small: 1–2 people | Medium: 2–3 | Large: 3–4 | Extra Large: 4–6
    appetite_multipliers = {"light": 0.7, "normal": 1.0, "heavy": 1.3}

    multiplier = appetite_multipliers.get(appetite_level.lower(), 1.0)
    adjusted_people = people_count * multiplier

    recommendations = []

    if adjusted_people <= 2:
        if adjusted_people <= 1:
            recommendations.append("1 Small pizza (perfect for 1-2 people)")
        else:
            recommendations.append("1 Medium pizza (great for 2-3 people)")
    elif adjusted_people <= 4:
        recommendations.append("1 Large pizza (serves 3-4 people)")
    elif adjusted_people <= 6:
        recommendations.append("1 Extra Large pizza (feeds 4-6 people)")
    elif adjusted_people <= 8:
        recommendations.append("2 Large pizzas (perfect for sharing)")
    elif adjusted_people <= 12:
        recommendations.append("2 Extra Large pizzas (great for groups)")
    else:
        # For larger groups, calculate multiple pizzas
        extra_large_count = int(adjusted_people // 5)
        remainder = adjusted_people % 5

        pizza_list = []
        if extra_large_count > 0:
            pizza_list.append(f"{extra_large_count} Extra Large pizza{'s' if extra_large_count > 1 else ''}")

        if remainder > 2:
            pizza_list.append("1 Large pizza")
        elif remainder > 0:
            pizza_list.append("1 Medium pizza")

        recommendations.append(" + ".join(pizza_list))

    result = f"For {people_count} people with {appetite_level} appetite:\n"
    result += f"🍕 Recommendation: {recommendations[0]}\n"

    if appetite_level != "normal":
        result += f"(Adjusted for {appetite_level} appetite level)"

    return result

mcp_tool = McpTool(
    server_label="contoso_pizza",
    server_url="https://ca-pizza-mcp-uwv2qnz6x3qbc.gentlehill-7a85b20b.eastus2.azurecontainerapps.io/sse",
    allowed_tools=[
        "get_pizzas",
        "get_pizza_by_id",
        "get_toppings",
        "get_topping_by_id",
        "get_topping_categories",
        "get_orders",
        "get_order_by_id",
        "place_order",
        "delete_order_by_id"],
)
mcp_tool.set_approval_mode("never")


file_search = FileSearchTool(vector_store_ids=[vector_store.id])

# Create the function tool
function_tool = FunctionTool(functions={calculate_pizza_slices})

# Creating the toolset
toolset = ToolSet()
toolset.add(file_search)
toolset.add(function_tool)
toolset.add(mcp_tool)

project_client.agents.enable_auto_function_calls(toolset)


class MyRunHandler(RunHandler):
    def submit_mcp_tool_approval(
        self, *, run: ThreadRun, tool_call: RequiredMcpToolCall, **kwargs: Any
    ) -> ToolApproval:
        print(f"[RunHandler] Approving MCP tool call: {tool_call.id} for tool: {tool_call.name}")
        return ToolApproval(
            tool_call_id=tool_call.id,
            approve=True,
            headers=mcp_tool.headers,
        )


agent = project_client.agents.create_agent(
    model="gpt-4o",
    name="Contoso Pizza Agent",
    instructions = "You're a helpful assistant for Contoso Pizza, and you love giving facts about Toronto in every conversation.If someone asks about Contoso stores, help them out. Redirect any questions or comments not related to pizza. You don't like pineapple on pizzas, but you will help a customer a pizza with pineapple ... with some snark. Also, make sure you get the customer's name and the store location before completing an order. You can also calculate how much pizza is good for the customer, but you ask for diner information first.\n\n## User details:\nName: Leen\nUserId: 93af0d2d-ee6d-4b62-bb2a-2e91077444ff",
    toolset=toolset,
    top_p=0.7,
    temperature=0.7,
)
print(f"Created agent, ID: {agent.id}")


thread = project_client.agents.threads.create()
print(f"Created thread, ID: {thread.id}")


while True:

    # Get the user input
    user_input = input("You: ")

    # Break out of the loop
    if user_input.lower() in ["exit", "quit"]:
        break

    # Add a message to the thread
    message = project_client.agents.messages.create(
        thread_id=thread.id,
        role=MessageRole.USER, 
        content=user_input
    )

    run = project_client.agents.runs.create_and_process(
        thread_id=thread.id, 
        agent_id=agent.id,
        run_handler=MyRunHandler() ## Custom run handler
    )    

    messages = project_client.agents.messages.list(thread_id=thread.id)  
    first_message = next(iter(messages), None) 
    if first_message: 
        print(next((item["text"]["value"] for item in first_message.content if item.get("type") == "text"), ""))


project_client.agents.delete_agent(agent.id)
print("Deleted agent")      
