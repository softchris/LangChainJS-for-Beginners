# Chapter 1: Introduction to LangChain.js

Welcome to your first step in building AI-powered applications with LangChain.js! In this chapter, you'll learn what LangChain.js is and why it exists, explore its core concepts like models, prompts, and tools, and make your first AI call using GitHub Models. By the end, you'll understand how LangChain.js provides a consistent interface across different AI providers, making it easy to switch between them with just environment variables.

## Prerequisites

- Completed [Course Setup](../00-course-setup/README.md)

## 🎯 Learning Objectives

By the end of this chapter, you'll be able to:

- ✅ Understand what LangChain.js is and why it exists
- ✅ Recognize common AI application patterns
- ✅ Set up a development environment
- ✅ Make your first LLM call using GitHub Models

---

## 📖 Introduction: The Hardware Store Analogy

Let's start with a simple comparison that shows why LangChain.js exists.

**LangChain.js is like a hardware store for AI development.** When you need to build a house, you don't make your own nails and hammers - you go to a hardware store. Similarly, when building AI apps, you don't need to create everything from scratch.

Instead of building your own tools, LangChain.js gives you:
- Ready-made components (like chat models and prompts)
- Tools that work with any AI company (OpenAI, Azure, etc.)
- Proven patterns that other developers have already tested

**The result?** You spend time building your cool AI app, not recreating basic tools that already exist.

Now that you understand why LangChain.js exists, let's dive deeper into what it actually does for you.

---

## 🧠 What is LangChain.js?

LangChain.js is your complete toolkit for building AI-powered applications.

LangChain.js is a **toolkit for building AI-powered apps** using Large Language Models (think ChatGPT, but in your own programs).

### The Problem It Solves

Imagine trying to build an AI chatbot without any help. You'd face these challenges:

- Write completely different code for each AI company (OpenAI, Azure, etc.)
- Build your own system to manage conversations
- Create tools from scratch for the AI to use
- Handle memory and chat history yourself
- Figure out how to make AI agents that can think and decide

That's a lot of work before you even start building your actual app!

### The LangChain.js Solution

LangChain.js solves these problems by giving you:

- **[Provider](../GLOSSARY.md#provider) abstraction** - Switch between OpenAI, Azure, Anthropic with minimal code changes
- **Prompt templates** - Reusable, testable prompts
- **Tools** - Extend AI with custom functions and APIs
- **Memory** - Built-in conversation history
- **Agents** - Decision-making AI that can use tools

With this foundation, let's explore the specific building blocks you'll use to create your AI applications.

---

## 🏗️ Core Concepts Overview

Now let's break down the main building blocks you'll use to create AI applications.

LangChain.js has 5 main pieces that work together like LEGO blocks:

**🧠 [Models](../GLOSSARY.md#model)**: The AI "brain" that thinks and responds (like ChatGPT)
- You'll use this today!
- It's like having a smart friend who can answer questions

**💬 [Prompts](../GLOSSARY.md#prompt)**: How you talk to the AI using templates you can reuse
- Learn this in [Chapter 3](../03-prompts-messages-outputs/README.md)
- Think of it like having a script for different conversations

**🛠️ [Tools](../GLOSSARY.md#tool)**: Give your AI superpowers like calculating math or searching the web
- Build these in [Chapter 4](../04-function-calling-tools/README.md)
- Like giving your AI friend a calculator and internet access

**🤖 [Agents](../GLOSSARY.md#agent)**: Smart AI that can think, plan, and decide which tools to use
- Create these in [Chapter 5](../05-agents-mcp/README.md)
- It's like having an AI assistant who knows when to use different tools

**🧠 [Memory](../GLOSSARY.md#memory)**: Help your AI remember past conversations
- Set this up in [Chapter 2](../02-chat-models/README.md)
- Just like you remember talking to friends yesterday

Think of these like ingredients in a recipe - you'll combine them in different ways to create amazing AI apps.

---

### How These Concepts Work Together

Here's how all these pieces work together in a real AI app:

```
User Input → [Memory] → [Prompts] → [Tools/Agents] → [Models] → Response
```

**Think of it like ordering at a restaurant:**

1. **You tell the waiter what you want** (User Input)
2. **The waiter remembers your preferences** (Memory) - "Oh, you're allergic to nuts!"
3. **They write your order clearly for the kitchen** (Prompts) - No confusion about what you want
4. **The chef uses different cooking tools** (Tools/Agents) - Oven, mixer, whatever is needed
5. **The kitchen prepares your meal** (Models) - The actual cooking happens
6. **You get your delicious food** (Response) - Perfect meal delivered!

This is exactly how your AI app will work - each piece has a specific job, but they all work together to give you amazing results.

**Don't worry about understanding everything right now!** You'll learn each piece by actually building with it. 

Now it's time to stop reading and start building! Let's create your first AI-powered program.

---

## 💻 Hands-On: Your First LLM Call

Time to write some code and see LangChain.js in action!

You're about to create your very first AI-powered program. This is like saying "Hello, World!" but to an AI instead of a regular computer.

### Example 1: Hello World

In this example, you'll build a program that asks an AI a question and gets an answer back. It's that simple!

**Code**: [`code/01-hello-world.ts`](./code/01-hello-world.ts)
**Run**: `tsx 01-introduction/code/01-hello-world.ts`

This example shows the simplest possible LangChain.js application. Let's build it step by step:

**Step 1: Import what we need**
```typescript
import { ChatOpenAI } from "@langchain/openai";
import "dotenv/config";
```

**Step 2: Create the AI model**
```typescript
const model = new ChatOpenAI({
  model: process.env.AI_MODEL,
  configuration: { baseURL: process.env.AI_ENDPOINT },
  apiKey: process.env.AI_API_KEY
});
```

**Step 3: Ask the AI a question**
```typescript
const response = await model.invoke("What is LangChain in one sentence?");
console.log("🤖 AI Response:", response.content);
```

**Complete example** (see [`code/01-hello-world.ts`](./code/01-hello-world.ts)):
```typescript
import { ChatOpenAI } from "@langchain/openai";
import "dotenv/config";

async function main() {
  console.log("🚀 Hello LangChain.js!\n");

  // Step 2: Create a chat model instance
  const model = new ChatOpenAI({
    model: process.env.AI_MODEL,
    configuration: { baseURL: process.env.AI_ENDPOINT },
    apiKey: process.env.AI_API_KEY
  });

  // Step 3: Make your first AI call!
  const response = await model.invoke("What is LangChain in one sentence?");
  console.log("🤖 AI Response:", response.content);
}

main().catch(console.error);
```

> **🤖 Try with [GitHub Copilot](https://github.com/features/copilot) Chat:** Want to explore this code further? Open this file in your editor and ask Copilot:
> - "What does the invoke() method return and how do I access different properties?"
> - "How does the configuration baseURL work with different AI providers?"

### Expected Output

When you run this example with `tsx 01-introduction/code/01-hello-world.ts`, you'll see:

```
🚀 Hello LangChain.js!

🤖 AI Response: LangChain is a framework for building applications powered by large language models (LLMs).

✅ Success! You just made your first LangChain.js call!
```

### How It Works

**Let's break down what happens step by step:**

1. **Import the AI**: We bring in `ChatOpenAI` - this is like importing a smart friend who can answer questions
2. **Set up the AI**: We create our AI friend and tell it:
   - Which model to use (like choosing between a basic or advanced calculator)
   - Where to find the AI service online (the endpoint)
   - Our password to use the service (the API key)
3. **Ask a question**: We use `invoke()` to send our question (think of it like sending a text message)
4. **Get the answer**: The AI thinks for a moment and sends back a response

**Why do we use those weird variable names?**

You might notice `process.env.AI_MODEL` instead of just writing the model name directly. Here's why this is smart:

- `AI_MODEL` tells the AI which "brain" to use (like `gpt-5` or `gpt-5-mini`)
- `AI_ENDPOINT` tells it where to find the AI online (like a website address)
- `AI_API_KEY` is like a password to use the AI service

We store these in a secret `.env` file so we can easily switch between different AI companies without changing our code. It's like having speed-dial numbers for different pizza places - change the number, same ordering process!

We store these in a secret `.env` file so we can easily switch between different AI companies without changing our code. Pretty cool, right?

Now that you've made your first AI call, let's learn how to have much better conversations with AI by being more specific about what we want.

---

## 💬 Understanding Messages

Time to level up your AI conversations! Instead of just asking simple questions, you'll learn to control exactly how the AI behaves.

AI works best when you're clear about who's talking and what their role is. 

Think of it like directing a school play:
- **Director's notes** tell actors how to behave (SystemMessage)
- **Student lines** are what students say (HumanMessage)  
- **Actor responses** happen naturally during the play (AIMessage)

LangChain.js lets you be the director using message types:

- `SystemMessage` = Director's instructions ("Act like a helpful teacher")
- `HumanMessage` = What the user says ("Explain quantum computing")
- `AIMessage` = What the AI responds (happens automatically)

This gives you much better control over how the AI behaves and responds. Instead of random answers, you get exactly the personality and style you want!

### Example 2: Message Types

Let's build this step by step to see how messages work:

**Step 1: Set up the basics**
```typescript
import { ChatOpenAI } from "@langchain/openai";
import { HumanMessage, SystemMessage } from "langchain";
import "dotenv/config";
```

**Step 2: Create your AI model**
```typescript
const model = new ChatOpenAI({
  model: process.env.AI_MODEL,
  configuration: { baseURL: process.env.AI_ENDPOINT },
  apiKey: process.env.AI_API_KEY
});
```

**Step 3: Create structured messages**
```typescript
const messages = [
  new SystemMessage("You are a helpful AI assistant who explains things simply."),
  new HumanMessage("Explain quantum computing to a 10-year-old."),
];
```

**Step 4: Send messages and get response**
```typescript
const response = await model.invoke(messages);
console.log("🤖 AI Response:", response.content);
```

**Complete example** (see [`code/02-message-types.ts`](./code/02-message-types.ts)):
```typescript
async function main() {
  console.log("🎭 Understanding Message Types\n");

  const model = new ChatOpenAI({ /* config */ });

  const messages = [
    new SystemMessage("You are a helpful AI assistant who explains things simply."),
    new HumanMessage("Explain quantum computing to a 10-year-old."),
  ];

  const response = await model.invoke(messages);
  console.log("🤖 AI Response:", response.content);
}
```

> **🤖 Try with [GitHub Copilot](https://github.com/features/copilot) Chat:** Want to explore this code further? Open this file in your editor and ask Copilot:
> - "What's the difference between SystemMessage and HumanMessage?"
> - "How would I add an AIMessage to continue this conversation?"

### Expected Output

When you run this example with `tsx 01-introduction/code/02-message-types.ts`, you'll see:

```
🎭 Understanding Message Types

🤖 AI Response: Quantum computing is like having a super-fast magic box that can try many different solutions to a puzzle at the same time! While regular computers look at one answer at a time, quantum computers can explore lots of possibilities all at once, which helps them solve really hard problems much faster.
```

### How It Works

**Think of messages like giving someone specific instructions:**

- **SystemMessage**: "You are a helpful teacher who explains things simply" (sets the AI's personality)
- **HumanMessage**: "Explain quantum computing to a 10-year-old" (what the user asks)
- **AIMessage**: The AI's response (happens automatically when it replies)

**What happens in this example:**

1. **Step 1**: SystemMessage tells the AI "be a simple teacher"
2. **Step 2**: HumanMessage asks about quantum computing for a 10-year-old
3. **Step 3**: The AI combines both instructions and gives a kid-friendly explanation
4. **Result**: Instead of a complex scientific explanation, you get an easy-to-understand answer!

**Why is this better than just asking a simple question?**

- You control the AI's personality (friendly teacher vs serious professor)
- The AI remembers the conversation context
- You get more consistent, useful answers
- It's like having a conversation with rules instead of random chatter

With message control mastered, let's explore how to choose the best AI "brain" for your specific needs.

---

## 🔄 Comparing Models

Now let's explore how different AI models work and help you choose the right one for your projects.

GitHub Models gives you access to multiple AI "brains" - some are smarter but slower, others are faster but simpler. 

It's like choosing between different types of calculators:
- **gpt-5**: Like a scientific calculator - very smart, handles complex problems, but takes more time and costs more
- **gpt-5-mini**: Like a basic calculator - fast, cheap, perfect for simple math

**How do you choose?** Easy! Test both with your actual questions and see which one gives you the answers you need. Think of it like trying on shoes - you want to see which one fits your project best.

Let's try this right now with a programming question!

### Example 3: Model Comparison

Let's build a model comparison tool step by step:

**Step 1: Set up the comparison**
```typescript
const prompt = "Explain recursion in programming in one sentence.";
const models = ["gpt-5", "gpt-5-mini"];
```

**Step 2: Test each model (inside a loop)**
```typescript
for (const modelName of models) {
  console.log(`\n📊 Testing: ${modelName}`);
  console.log("─".repeat(50));

  // Create model instance for this specific model
  const model = new ChatOpenAI({
    model: modelName,
    configuration: { baseURL: process.env.AI_ENDPOINT },
    apiKey: process.env.AI_API_KEY
  });

  // Ask the same question
  const response = await model.invoke(prompt);
  console.log(`Response: ${response.content}`);
}
```

**Complete example** (see [`code/03-model-comparison.ts`](./code/03-model-comparison.ts)):
```typescript
import { ChatOpenAI } from "@langchain/openai";
import "dotenv/config";

async function compareModels() {
  console.log("🔬 Comparing AI Models\n");

  const prompt = "Explain recursion in programming in one sentence.";
  const models = ["gpt-5", "gpt-5-mini"];

  for (const modelName of models) {
    // Create and test each model...
  }
}
```

> **🤖 Try with [GitHub Copilot](https://github.com/features/copilot) Chat:** Want to explore this code further? Open this file in your editor and ask Copilot:
> - "Why do we create a new ChatOpenAI instance inside the loop?"
> - "How can I add another model to this comparison?"

### Expected Output

When you run this example with `tsx 01-introduction/code/03-model-comparison.ts`, you'll see:

```
🔬 Comparing AI Models


📊 Testing: gpt-5
──────────────────────────────────────────────────
Response: Recursion in programming is a technique where a function calls itself to solve smaller instances of the same problem until it reaches a base case.


📊 Testing: gpt-5-mini
──────────────────────────────────────────────────
Response: Recursion is when a function calls itself to solve a problem by breaking it down into smaller, similar sub-problems.

✅ Comparison complete!
```

### How It Works

**Here's what the code does step by step:**

1. **Prepare the test**: We write one question about recursion (a programming concept)
2. **Set up the contestants**: We pick two models to test: `gpt-5` and `gpt-5-mini`
3. **Run the test**: For each model, we create a new AI "brain" and ask the same question
4. **Compare results**: We show both answers side by side so you can see the differences

**What you'll discover:**

- **gpt-5**: Gives longer, more detailed answers (like a college professor)
- **gpt-5-mini**: Gives shorter, simpler answers (like a helpful friend)
- **Both are correct**: They just explain things differently
- **Choose based on your needs**: Complex projects → gpt-5, Simple tasks → gpt-5-mini

It's like asking the same math question to both a professor and a tutor - you'll get correct answers, but in different styles!

Before we wrap up, here's something amazing about LangChain.js - all your code can work with different AI companies!

---

## 🔄 Switching to Azure AI Foundry

**Want to use Azure AI Foundry instead of GitHub Models?** All the code you just wrote will work with zero changes!

Simply update your `.env` file with your Azure endpoint and API key. For detailed setup instructions, see the [Azure AI Foundry Setup](../00-course-setup/APPENDIX.md#azure-ai-foundry-setup).

Now let's step back and see the big picture of everything you've learned.

---

## 🗺️ Visual Learning: How LangChain.js Works

Let's see how all the pieces you just learned about fit together in a simple diagram.

```mermaid
flowchart TD
    A[🧑 You ask a question] --> B[📝 LangChain.js formats it]
    B --> C[🤖 AI Model thinks]
    C --> D[💬 You get an answer]
    
    E[Your Code] --> F[LangChain.js Toolkit]
    F --> G[GitHub Models]
    F --> H[Azure AI]
    F --> I[OpenAI]
    
    style A fill:#e1f5fe
    style D fill:#e8f5e8
    style F fill:#fff3e0
```

**What this shows:**
- **Top row**: The simple flow of asking a question and getting an answer
- **Bottom row**: How LangChain.js connects your code to different AI companies
- **The magic**: You write code once, but it can work with any AI provider

Ready to practice what you've learned? Let's do a quick challenge!

## 🎮 Try This Yourself!

**Quick Challenge**: Before moving to the next section, try changing the question in Example 1:

1. Open `code/01-hello-world.ts`
2. Change the question from "What is LangChain in one sentence?" to "Explain AI in simple terms"
3. Run it again and see the different response!
4. Try asking about your favorite hobby or subject

**Bonus Points**: Can you predict what will happen if you change from `gpt-5-mini` to `gpt-5` in your `.env` file?

Now let's celebrate what you've accomplished and see how it connects to your AI journey ahead.

---

## 🎓 What You Just Learned

Let's recap the key ideas from this chapter - these are the foundation for everything else you'll build:

✅ **LangChain.js is like a universal toolkit** - Instead of learning different code for each AI company, you learn one way that works everywhere

✅ **Building blocks work together** - Models, prompts, tools, agents, and memory combine like LEGO pieces to create amazing AI apps

✅ **GitHub Models is perfect for learning** - It's free, fast, and gives you access to powerful AI models while you're learning

✅ **Switching AI providers is easy** - Change a few settings in your `.env` file, and your code works with different companies (GitHub, Azure, OpenAI)

✅ **Messages have superpowers** - SystemMessage, HumanMessage, and AIMessage help you control exactly how the AI behaves and responds

**Most importantly**: You've just made your first AI application! That's a huge step. From here, each chapter builds on what you know to create more powerful and interesting AI programs.

But wait - where will you actually see these concepts in the real world? Let's connect what you just learned to apps you use every day.

## 🌟 Real-World Connection: Why This Matters

**Where you'll see these concepts in real apps:**

- **Netflix recommendations**: Uses AI models to understand what you like
- **Customer service chatbots**: Combine prompts, memory, and tools to help customers
- **Writing assistants**: Use system messages to set different writing styles (formal, casual, creative)
- **Voice assistants**: Use agents to decide whether to play music, check weather, or search the web
- **Game NPCs**: Use memory to remember your previous conversations and choices

**Your next steps**: Now that you understand the basics, you're ready to build these kinds of applications yourself. Each chapter teaches you one more piece of the puzzle!

---

## 🏆 Assignment

Ready to practice? Complete the challenges in [assignment.md](./assignment.md)!

The assignment includes:
1. **System Prompts Experiment** - Learn how SystemMessage affects AI behavior
2. **Model Performance Comparison** (Bonus) - Compare multiple models on the same task

---

## 📚 Additional Resources

- [LangChain.js Concepts](https://js.langchain.com/docs/concepts/)
- [GitHub Models Marketplace](https://github.com/marketplace/models)
- [Chat Models Documentation](https://js.langchain.com/docs/integrations/chat/)

**💡 Want more examples?** Check out the [`samples/`](./samples/) folder for additional code examples that demonstrate other useful concepts and patterns!

---

## 🗺️ Navigation

- **Previous**: [00-course-setup](../00-course-setup/README.md)
- **Next**: [02-chat-models](../02-chat-models/README.md)
- **Home**: [Course Home](../README.md)

---

## 💬 Questions or stuck?

If you get stuck or have any questions about building AI apps, join:

[![Azure AI Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_Community_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

If you have product feedback or errors while building visit:

[![Azure AI Foundry Developer Forum](https://img.shields.io/badge/GitHub-Azure_AI_Foundry_Developer_Forum-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)
