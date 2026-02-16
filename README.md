# LLM-exploration

# Claude API Tool-Use POC - Todo List

## Phase 1: Setup & Learning (2-3 hours)
- [ ] Read Anthropic's Tool Use documentation: https://docs.anthropic.com.en/docs/build-with-claude/tool-use
- [ ] Sign up for/verify Anthropic API access
- [ ] Install required dependencies:
  - [ ] Python 3.8+ (or Node.js if you prefer)
  - [ ] Anthropic SDK (`pip install anthropic` or `npm install @anthropic-ai/sdk`)
  - [ ] Any other libraries you'll need (requests, etc.)
- [ ] Review the tool-use API examples in the documentation
- [ ] Understand the request/response flow for tool definitions and tool results

## Phase 2: Project Planning (30 minutes - 1 hour)
- [ ] **Decide on your project scope.** Pick ONE of these or similar:
  - **Code Analyzer Agent** — Takes a code snippet, uses tools to analyze complexity, suggest optimizations, check for common bugs
  - **Development Assistant** — Takes a problem description, uses tools to search documentation, generate boilerplate, test solutions
  - **Data Pipeline Builder** — Describes a data transformation, uses tools to write SQL, validate schemas, check performance
  - **API Integration Helper** — Describes desired functionality, uses tools to generate API calls, handle errors, format responses
- [ ] Define 2-3 specific tools your agent will use
  - Example: `analyze_code`, `search_documentation`, `generate_boilerplate`
  - Example: `write_sql_query`, `validate_schema`, `estimate_performance`
- [ ] Sketch out a simple workflow: What does the user ask → What tools does Claude need → What's the final result?

## Phase 3: Build the Tool Definitions (1-2 hours)
- [ ] Create your tool definitions (JSON schema format)
  - [ ] Define each tool's name, description, and parameters
  - [ ] Make descriptions clear and specific (Claude uses these to decide when to call the tool)
  - [ ] Test that your JSON schemas are valid
- [ ] Create mock implementations for each tool
  - [ ] These don't need to be complex—they can return hardcoded or simulated results
  - [ ] Example: `analyze_code()` could return a simple dict with complexity metrics
  - [ ] Example: `search_documentation()` could return pre-canned results from your test data

## Phase 4: Build the Agentic Loop (2-3 hours)
- [ ] Write the main agent loop that:
  - [ ] Takes user input (a prompt/request)
  - [ ] Sends request to Claude with tool definitions
  - [ ] Receives Claude's response (may include tool calls)
  - [ ] Checks if Claude called any tools
  - [ ] If tools were called:
    - [ ] Extract tool names and parameters
    - [ ] Execute the mock tools
    - [ ] Collect results
    - [ ] Send results back to Claude with context
  - [ ] Repeat until Claude stops calling tools and provides final response
- [ ] Add basic error handling:
  - [ ] Handle API errors gracefully
  - [ ] Validate tool parameters before execution
  - [ ] Handle cases where tools fail

## Phase 5: Test & Iterate (1-2 hours)
- [ ] Test with simple user inputs
  - [ ] Does Claude correctly identify which tools to call?
  - [ ] Are tool results being passed back correctly?
  - [ ] Does Claude generate a sensible final answer?
- [ ] Test with complex/edge cases
  - [ ] Does Claude chain multiple tools together?
  - [ ] Does it handle tool failures gracefully?
  - [ ] Does it know when NOT to call tools?
- [ ] Refine tool descriptions if Claude isn't calling the right tools
- [ ] Document what you learned

## Phase 6: Polish & Document (30 minutes - 1 hour)
- [ ] Add code comments explaining the agentic loop
- [ ] Create a README that explains:
  - [ ] What problem the agent solves
  - [ ] How the tool-use pattern works
  - [ ] How to run the project
  - [ ] What you learned about agentic patterns
- [ ] Clean up code (remove debug prints, etc.)
- [ ] Push to GitHub (optional but good for showing your work)

---

## Time Estimate
**Total: 7-12 hours** across a few days/weekend

## Why This Matters for Your Application
- ✅ Shows hands-on understanding of how agentic systems work
- ✅ Demonstrates you can read API docs and implement against them
- ✅ Proves you understand tool orchestration and chaining
- ✅ Gives you concrete examples to mention in interviews
- ✅ Shows intellectual curiosity about AI/LLM capabilities

## Pro Tips
1. **Start simple** — A working 2-tool agent is better than a broken 5-tool agent
2. **Focus on the loop, not the tools** — The interesting part is how Claude decides when to call tools, not the tool implementations
3. **Test incrementally** — Don't build everything then test; test after each phase
4. **Keep notes** — Write down what surprised you or what you learned—great interview talking points
5. **Show your work** — Even if incomplete, a GitHub repo with clear commits tells a story better than a finished polished project with no history
