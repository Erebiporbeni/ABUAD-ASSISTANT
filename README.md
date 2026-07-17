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