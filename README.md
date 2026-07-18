Abuad Assist maintains conversational context using session-based memory. Each user is assigned a unique session ID, allowing the chatbot to retrieve previous messages from Postgres Chat Memory. This enables natural, multi-turn conversations where the assistant remembers information shared earlier in the session. 

                          Abuad Assist Architecture

                                      User
                                       │
                                       ▼
                               Lovable Chat UI
                                       │
                                       ▼
                                 n8n Webhook
                                       │
                                       ▼
                                   AI Agent
                            ┌────────┴─────────┐
                            ▼                      ▼
                    Postgres Memory    Supabase Vector Store
                            │                       │
                            ▼                       ▼
                       Conversation       ABUAD Documents
                          History         (Embeddings)
                             └────────┬─────────┘
                                        ▼
                                   Chat Model
                                        │
                                        ▼
                               Response to User
