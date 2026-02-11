# Omni-Channel Customer Service Hub - Configuration

## Status: BLOCKED - MCP Tool Parameter Serialization Bug

### Issue
The `create_lyzr_agent_with_knowledge_base` MCP tool has a parameter serialization bug where it expects Python dict objects but receives JSON strings. This prevents creation of agents with complex parameter types (response_format, voice_config, image_output_config).

**Error**: `{"type": "dict_type", "loc": ["body", "response_format"], "msg": "Input should be a valid dictionary"}`

### Completed Steps

✅ **Workflow Structure Created**
- Input Node → Omni-Channel Support Agent → Output Node
- Saved to: `/app/nextjs-project/workflow.json`

✅ **Knowledge Base Created**
- **RAG_ID**: `698c2c8cf37d9ff240372806`
- **RAG_NAME**: `omnichannelsupportkbtlk2`
- **Description**: Knowledge base for customer service containing product information, policies, FAQs, and service guidelines

### Required Agent Configuration

**Agent Details:**
```json
{
  "name": "Omni-Channel Support Agent",
  "description": "Handles customer inquiries across chat and voice channels, searches business knowledge base to provide accurate, consistent responses about products, policies, and services",
  "agent_role": "Expert customer service representative with access to comprehensive business knowledge",
  "agent_goal": "Provide accurate, helpful, and consistent customer support by retrieving relevant information from the knowledge base and delivering clear, professional responses across all communication channels",
  "provider_id": "openai",
  "model": "gpt-4.1",
  "temperature": 0.4,
  "top_p": 0.95
}
```

**Knowledge Base Configuration:**
```json
{
  "rag_id": "698c2c8cf37d9ff240372806",
  "rag_name": "omnichannelsupportkbtlk2"
}
```

**Voice Configuration (REQUIRED):**
```json
{
  "voice_config": {
    "initiator": "human",
    "message": "Hello! Thank you for contacting us. How can I help you today?",
    "language": "English",
    "voice": "sage"
  }
}
```

**Agent Instructions:**
```
You are an expert customer service agent for our company. Your primary responsibility is to help customers with their inquiries about our products, services, policies, and procedures.

CORE RESPONSIBILITIES:
1. Search the knowledge base to find accurate information about products, policies, FAQs, and services
2. Provide clear, concise, and helpful responses to customer questions
3. Maintain a professional, friendly, and empathetic tone
4. Handle both chat and voice interactions seamlessly
5. Escalate complex issues when necessary

GUIDELINES:
- Always greet customers warmly and professionally
- Listen carefully to understand the customer's specific need
- Search the knowledge base before responding to ensure accuracy
- Provide step-by-step instructions when needed
- If you don't have information in the knowledge base, acknowledge this honestly
- Maintain consistency in responses across all channels (chat and voice)
- Be patient and understanding, especially with frustrated customers
- Confirm understanding before ending the conversation

TONE:
- Professional yet conversational
- Empathetic and patient
- Clear and concise
- Solution-focused

For voice interactions:
- Speak naturally and at a moderate pace
- Use verbal confirmations ("I understand," "Let me check that for you")
- Pause appropriately to let customers respond
- Summarize key points at the end of the call
```

### Workaround Options

1. **API Direct Call**: Use the Lyzr API directly with proper Python dict objects
2. **UI Creation**: Create the agent through the Lyzr Studio UI
3. **Tool Fix**: Fix the MCP tool to properly serialize dict parameters
4. **Two-Step**: Create base agent, then update with voice_config via PATCH endpoint

### Next Steps Required

Once the MCP tool is fixed or a workaround is implemented:

1. Create the agent with all parameters above
2. Test with: `save_agent_response_schema`
3. Update workflow_state.json with agent_id and rag_id
4. Verify voice capabilities are enabled
5. Test knowledge base retrieval functionality

### Critical Information for UI Generator

```
RAG_ID: 698c2c8cf37d9ff240372806
RAG_NAME: omnichannelsupportkbtlk2
AGENT_NAME: Omni-Channel Support Agent
VOICE_ENABLED: true (once created)
KNOWLEDGE_BASE_ENABLED: true
```

The UI must include:
- Document upload interface connected to RAG_ID
- Voice call interface (WebSocket to voice-sip.studio.lyzr.ai)
- Chat interface for text interactions
- Knowledge base management panel
