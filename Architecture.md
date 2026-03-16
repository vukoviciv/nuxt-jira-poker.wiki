# Technology stack
### **Core**

Nuxt (Nitro), Vue, Typescript

### **Database**


Prisma (postgres)

### **Web Sockets**


Socket.io, socket.io-client

### **AI integration**
TBD

### **JIRA integration**

No dedicated Jira SDK - REST APi is called directly (with ofetch).
Potentially use Zod for validation of the API responses.

### **AWS Infrastructure**
TBD

# Database schema
**Models**:

- User
- Room
- Vote
- 

# Design

The app is build as modular monolith. Modules communicate through shared internal event bus

### **Modules**

- Auth
- Jira
- Voting
- AI
- Realtime (web sockets server, room channels, event broadcasting)
- Shared