# A19: AI Agents and Tool Calling

Technical presentation for the course Team Project - IT, University of Vistula. Basic track (theory).

## Authors

| Student ID | GitHub | Contribution |
|---|---|---|
| 73226 | [vistula-team-project-73226](https://github.com/vistula-team-project-73226) | Introduction, message-level tool calling, agent loop, tool design |
| 73405 | [vistula-team-project-73405](https://github.com/vistula-team-project-73405) | Approval, validation, prompt injection, example design, summary |

## Links

- Repository: https://github.com/vistula-team-project-73405/presentation-ai-agents-tool-calling
- Video (YouTube): https://www.youtube.com/watch?v=U9KpK0InXMg
- Presentation (PPTX): https://github.com/vistula-team-project-73405/presentation-ai-agents-tool-calling/blob/main/presentation.pptx

## Learning objectives

After watching, you should be able to:

- Explain what an AI agent is and how it differs from a plain chatbot.
- Describe how a model calls a tool using a schema.
- Follow the agent execution loop and how it handles errors.
- Explain permission boundaries and human approval.
- Describe prompt injection and ways to limit the damage.

## Outline

1. Introduction
2. Tools and tool schemas
3. How the model and tools interact
4. The execution loop and error handling
5. Permissions, human approval and prompt injection
6. Example design: a task assistant (design only, not implemented)
7. Summary and limitations

## Files

- `presentation.pptx`: Slides with speaker notes.

## References

- Yao et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629).
- Schick et al., [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/abs/2302.04761).
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/).
- [JSON Schema](https://json-schema.org/).
- OpenAI, [Function calling guide](https://platform.openai.com/docs/guides/function-calling).
- Anthropic, [Tool use overview](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview).

## AI use

AI tools were used to help prepare the slides, notes and this README.
