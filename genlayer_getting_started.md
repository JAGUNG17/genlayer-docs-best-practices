# Getting Started with GenLayer

Welcome to the future of Intelligent Contracts! This guide will take you from zero to deploying your first AI-powered contract on GenLayer.

---

## 1. Prerequisites

Before you begin, ensure you have the following installed:
- **Python 3.10+**
- **pip** (Python package manager)
- **Node.js & npm** (for GenLayer CLI)

---

## 2. Installation

Install the GenLayer SDK and CLI to start developing locally.

```bash
# Install GenLayer SDK
pip install py-genlayer

# Install GenLayer CLI
npm install -g @genlayer/cli
```

---

## 3. Create Your First Intelligent Contract

Create a new file named `MyFirstContract.py`.

```python
# { "Depends": "py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6" }
from genlayer import *
import typing

class MyFirstContract(gl.Contract):
    # State variable to store the AI's response
    ai_response: str

    def __init__(self):
        self.ai_response = "Waiting for input..."

    @gl.public.write
    def ask_ai(self, question: str):
        """
        Ask the AI a question and store the response.
        """
        def get_response() -> str:
            task = f"Answer this question in 10 words or less: {question}"
            return gl.nondet.exec_prompt(task)

        # Use strict_eq to ensure all validators agree on the response
        self.ai_response = gl.eq_principle.strict_eq(get_response)

    @gl.public.view
    def get_ai_response(self) -> str:
        """
        View the stored AI response.
        """
        return self.ai_response
```

---

## 4. Local Development & Testing

### Using GenLayer Studio
The easiest way to test your contract is through **GenLayer Studio**.
1. Open [GenLayer Studio](https://studio.genlayer.com/).
2. Upload your `MyFirstContract.py` file.
3. Deploy the contract to the simulator.
4. Call the `ask_ai` method and watch the AI response being generated and stored!

### Using the CLI
You can also deploy and interact with your contract using the CLI.

```bash
# Initialize a new project
genlayer init

# Deploy your contract
genlayer deploy MyFirstContract.py
```

---

## 5. Key Concepts to Remember

- **Intelligent Contracts**: They are Python classes that can call LLMs and access web data.
- **Non-determinism**: AI outputs can vary. GenLayer uses the **Equivalence Principle** to reach consensus.
- **Validators**: A group of nodes that execute your contract and agree on the result.

---

## 6. Next Steps

- Explore the [Best Practices Guide](./genlayer_best_practices.md) to learn how to write secure and efficient contracts.
- Check out the [Examples Repository](https://github.com/genlayer/examples) for more complex use cases.
- Join the [GenLayer Discord](https://discord.gg/genlayer) to connect with other developers.

Happy coding!
