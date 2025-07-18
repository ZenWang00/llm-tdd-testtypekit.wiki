## Last Phase Summary
### Completed Work
1. Set Up Project Environment
2. Run locally, integrate humaneval with langchain, then add the evaluation procedure to the github pipeline.

### Issues Encountered
1. VPN is not stable
2. The ultimate evaluation result of humaneval is low accuracy(**5%**), and the prompt should be changed later.
3. Discovered a version dependency conflict issue, which is now resolved by lowering the version.

### Completed Kanban Tasks
- [#1](https://github.com/ZenWang00/llm-tdd-testtypekit/issues/1): Set Up Unified Project Environment (requirements, .env, Docker)
- [#2](https://github.com/ZenWang00/llm-tdd-testtypekit/issues/2): Implement HumanEval Batch Runner
- [#3](https://github.com/ZenWang00/llm-tdd-testtypekit/issues/3): Evaluate Generated Code Using HumanEval Test Suites
- [#4](https://github.com/ZenWang00/llm-tdd-testtypekit/issues/4): [Bug]Vesion issue

## Next Phase Plan
1. Improve HumanEval pass rate to approximately **40%**
2. Set up and run MBPP benchmark and Achieve initial pass rate of **40%** through prompt tuning
3. Prompt process design: Use Prompt + Test → Code to generate the flow
### Timeline
Estimated duration: **5 days** for all tasks
## Paper Discussion
### Key Takeaways and Ideas Worth Adapting:
1. Manual Task Subset Selection
* The authors manually selected a subset of HumanEval tasks that were especially suitable for test-driven generation.
* This suggests that I should consider curating a focused set of tasks (e.g., from MBPP or HumanEval) where different test types (boundary, exception, etc.) are expected to matter significantly.

2. Failure-Driven Prompt Iteration
* TiCoder introduces a feedback loop where test failures are used to improve subsequent prompts or completions.
* While I may not implement full interaction cycles, their categorization of failure types (e.g., off-by-one, logic error) can inspire a failure taxonomy in my evaluation stage.

3. Custom Dataset Construction
- The authors built a small custom dataset to test scenarios where test-driven prompting is expected to work well.
- This gave them more control over task characteristics (e.g., logic complexity, presence of edge cases), allowing for more focused evaluations.
- For my project, this suggests that in addition to using HumanEval and MBPP, I might consider creating a **small handcrafted task set** where each test type is expected to play a distinct role.
- This can help validate whether certain test types (e.g., property-based vs boundary) provide more value depending on the task structure.

