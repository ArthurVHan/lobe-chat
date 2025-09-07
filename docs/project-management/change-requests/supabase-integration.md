Integrating LobeChat with Supabase can unlock powerful features like user authentication, persistent chat history, custom assistant configurations, and more. Since LobeChat is a Next.js application, you'll primarily be using the Supabase JavaScript client within your LobeChat codebase.

Here's a detailed guide on how to integrate LobeChat with Supabase, focusing on the most common use cases: **Authentication** and **Chat History Persistence**.

---

### Why Integrate LobeChat with Supabase?

1. **User Authentication:** Allow users to log in/sign up, protecting their data and providing personalized experiences.
2. **Persistent Chat History:** Save conversations to the cloud, allowing users to access them from any device, even if `localStorage` data is cleared.
3. **Custom Assistants/Prompts:** Store user-defined prompts or assistant configurations in the database.
4. **Usage Tracking:** Monitor API key usage per user for billing or analytics.
5. **Secure API Key Management:** Store LLM API keys securely (e.g., per user) in Supabase and retrieve them server-side, rather than exposing them directly.

---

### Core Integration Points

- **Supabase Project:** Your backend database, authentication, and API.
- **LobeChat Frontend (Client-side):** For user login/signup and initial data fetching.
- **LobeChat Backend (API Routes):** For securely interacting with LLM APIs and saving/loading sensitive user data (like chat history) to Supabase. This is crucial for security and performance.

---

### Step-by-Step Guide

#### 1. Supabase Project Setup

1. **Create a Supabase Project:**
   - Go to [Supabase](https://supabase.com/) and sign up/log in.
   - Create a new project. Remember your `Project URL` and `anon public` key (found in `Project Settings > API`).

2. **Enable Authentication (Optional, but Recommended):**
   - In your Supabase project dashboard, navigate to "Authentication."
   - Under "Settings," enable desired sign-in methods (Email, Google, GitHub, etc.).

3. **Create Database Tables (For Chat History):**
   - Navigate to "Table Editor."

   - **`users` table:** Supabase Auth automatically creates and manages this. You can extend it if needed.

   - **`conversations` table:**
     - `id` (UUID, Primary Key, Default: `gen_random_uuid()`)
     - `user_id` (UUID, Foreign Key to `auth.users.id`, NULLABLE=FALSE)
     - `title` (TEXT, NULLABLE=FALSE)
     - `created_at` (TIMESTAMPZ, Default: `now()`)
     - `updated_at` (TIMESTAMPZ, Default: `now()`)
     - `model` (TEXT, e.g., 'gpt-3.5-turbo', NULLABLE=TRUE)
     - `temperature` (NUMERIC, NULLABLE=TRUE)
     - `system_prompt` (TEXT, NULLABLE=TRUE)

   - **`messages` table:**
     - `id` (UUID, Primary Key, Default: `gen_random_uuid()`)
     - `conversation_id` (UUID, Foreign Key to `public.conversations.id`, NULLABLE=FALSE)
     - `user_id` (UUID, Foreign Key to `auth.users.id`, NULLABLE=FALSE)
     - `role` (TEXT, e.g., 'user', 'assistant', 'system', NULLABLE=FALSE)
     - `content` (TEXT, NULLABLE=FALSE)
     - `created_at` (TIMESTAMPZ, Default: `now()`)

4. **Set Up Row Level Security (RLS) for Chat History:**
   - RLS is CRUCIAL for multi-user applications to ensure users can only access their own data.
   - For `conversations` table:
     - Enable RLS (Toggle in the Table Editor).
     - **Policy for `SELECT` (View own conversations):**
       ```sql
       CREATE POLICY "Users can view their own conversations." ON "public"."conversations"
       FOR SELECT USING (auth.uid() = user_id);
       ```
     - **Policy for `INSERT` (Create own conversations):**
       ```sql
       CREATE POLICY "Users can create their own conversations." ON "public"."conversations"
       FOR INSERT WITH CHECK (auth.uid() = user_id);
       ```
     - **Policy for `UPDATE` (Update own conversations):**
       ```sql
       CREATE POLICY "Users can update their own conversations." ON "public"."conversations"
       FOR UPDATE USING (auth.uid() = user_id);
       ```
     - **Policy for `DELETE` (Delete own conversations):**
       ```sql
       CREATE POLICY "Users can delete their own conversations." ON "public"."conversations"
       FOR DELETE USING (auth.uid() = user_id);
       ```
   - Repeat similar RLS policies for the `messages` table, ensuring `user_id` matches `auth.uid()`.

#### 2. LobeChat Environment Configuration

1. **Clone LobeChat:** If you haven't already, clone the LobeChat repository:
   ```bash
   git clone https://github.com/lobehub/lobe-chat.git
   cd lobe-chat
   ```
2. **Install Dependencies:**
   ```bash
   pnpm install
   ```
3. **Create `.env.local`:** In the root of your LobeChat project, create a `.env.local` file and add your Supabase credentials:

   ```env
   # Supabase Credentials
   NEXT_PUBLIC_SUPABASE_URL="YOUR_SUPABASE_PROJECT_URL"
   NEXT_PUBLIC_SUPABASE_ANON_KEY="YOUR_SUPABASE_ANON_KEY"
   
   # LobeChat OpenAI related (if you're using OpenAI)
   OPENAI_API_KEY="YOUR_OPENAI_API_KEY"
   ACCESS_CODE="YOUR_ACCESS_CODE_FOR_LOBECHAT_IF_ENABLED" # Optional
   ```

   _Replace placeholders with your actual keys._

#### 3. Integrate Supabase Client

1. **Install Supabase Client:**
   ```bash
   pnpm add @supabase/supabase-js
   ```
2. **Create a Supabase Client Utility:**
   Create a file like `utils/supabase.ts` (or `src/utils/supabase.ts` depending on LobeChat's structure):

   ```typescript
   import { createClient } from '@supabase/supabase-js';

   const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL as string;
   const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY as string;

   export const supabase = createClient(supabaseUrl, supabaseAnonKey);
   ```

#### 4. LobeChat Authentication Integration (Custom Implementation)

LobeChat doesn't have a direct "Supabase Auth" plugin. You'll need to create custom UI elements or modify existing ones to handle Supabase authentication.

**Approach:** You'll likely want to create a custom login page or modal that uses Supabase Auth.

1. **Create a Login Page/Component:**
   - Create a new page `app/login/page.tsx` or a component in `components/auth/Login.tsx`.
   - Use the `supabase` client from `utils/supabase.ts` to implement sign-in/sign-up logic.

   ```tsx
   // Example (simplified) for app/login/page.tsx
   'use client';

   // Adjust path as needed
   import { useRouter } from 'next/navigation';
   import { useState } from 'react';

   import { supabase } from '@/utils/supabase';

   // Example (simplified) for app/login/page.tsx

   // Example (simplified) for app/login/page.tsx

   export default function LoginPage() {
     const [email, setEmail] = useState('');
     const [password, setPassword] = useState('');
     const [loading, setLoading] = useState(false);
     const [message, setMessage] = useState('');
     const router = useRouter();

     const handleLogin = async (e: React.FormEvent) => {
       e.preventDefault();
       setLoading(true);
       setMessage('');

       const { error } = await supabase.auth.signInWithPassword({ email, password });

       if (error) {
         setMessage(error.message);
       } else {
         setMessage('Logged in successfully!');
         router.push('/'); // Redirect to home or chat page
       }
       setLoading(false);
     };

     const handleSignUp = async (e: React.FormEvent) => {
       e.preventDefault();
       setLoading(true);
       setMessage('');

       const { error } = await supabase.auth.signUp({ email, password });

       if (error) {
         setMessage(error.message);
       } else {
         setMessage('Signed up successfully! Check your email for confirmation.');
         // Redirect or inform user to confirm email
       }
       setLoading(false);
     };

     return (
       <div style={{ padding: '20px', maxWidth: '400px', margin: 'auto' }}>
         <h1>Login / Sign Up</h1>
         <form style={{ display: 'flex', flexDirection: 'column', gap: '10px' }}>
           <input
             type="email"
             placeholder="Email"
             value={email}
             onChange={(e) => setEmail(e.target.value)}
           />
           <input
             type="password"
             placeholder="Password"
             value={password}
             onChange={(e) => setPassword(e.target.value)}
           />
           <button onClick={handleLogin} disabled={loading}>
             {loading ? 'Logging in...' : 'Login'}
           </button>
           <button onClick={handleSignUp} disabled={loading}>
             {loading ? 'Signing up...' : 'Sign Up'}
           </button>
           {message && <p>{message}</p>}
         </form>
       </div>
     );
   }
   ```

2. **Protect LobeChat Routes (Middleware):**
   - Create a `middleware.ts` file in your project root to protect the LobeChat routes (e.g., `/chat` or `/`) from unauthenticated users.

   ```typescript
   import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs';
   import { NextResponse } from 'next/server';
   import type { NextRequest } from 'next/server';

   export async function middleware(req: NextRequest) {
     const res = NextResponse.next();
     const supabase = createMiddlewareClient({ req, res });

     const {
       data: { session },
     } = await supabase.auth.getSession();

     // If the user is signed in and trying to access the login page, redirect to chat.
     if (session && req.nextUrl.pathname === '/login') {
       return NextResponse.redirect(new URL('/', req.url));
     }

     // If the user is NOT signed in and trying to access the main chat, redirect to login.
     if (!session && req.nextUrl.pathname === '/') {
       return NextResponse.redirect(new URL('/login', req.url));
     }

     return res;
   }

   // Specify the paths where the middleware should run
   export const config = {
     matcher: ['/', '/login'], // Adjust this array to protect specific paths
   };
   ```

#### 5. Chat History Persistence (Server-Side)

LobeChat manages its chat state internally, often using `localStorage`. To persist history with Supabase, you'll need to intercept actions that modify chat state and send them to your Supabase backend. The ideal place for this is LobeChat's API routes (e.g., `app/api/chat/route.ts`), as they handle the actual LLM interaction and can access the user's session securely.

**Key Idea:** When the LobeChat UI dispatches an action to save/update/delete a conversation or message, your custom code will forward this to Supabase instead of (or in addition to) `localStorage`.

1. **Identify LobeChat's Internal State Management:**
   LobeChat uses Zustand for state management. You'll need to find where conversations and messages are being added/updated/deleted. Look for files related to `chat/store` or `chat/services`.

2. **Modify LobeChat's API Routes (Backend Persistence):**
   LobeChat uses Next.js API routes for proxying LLM requests. This is a secure place to handle Supabase interactions as it runs server-side.
   - **Get `user_id` in API Routes:** In server-side API routes, you can get the current user session using `createRouteHandlerClient` from `@supabase/auth-helpers-nextjs`.

   ```typescript
   // app/api/chat-history/route.ts (or integrate into chat/route.ts)
   import { createRouteHandlerClient } from '@supabase/auth-helpers-nextjs';
   import { cookies } from 'next/headers';
   import { NextResponse } from 'next/server';

   export async function POST(req: Request) {
     const { type, payload } = await req.json(); // e.g., type: 'saveConversation', payload: { title, ... }
     const cookieStore = cookies();
     const supabase = createRouteHandlerClient({ cookies: () => cookieStore });

     const {
       data: { session },
     } = await supabase.auth.getSession();

     if (!session) {
       return new NextResponse('Unauthorized', { status: 401 });
     }

     const user_id = session.user.id;

     try {
       if (type === 'saveConversation') {
         const { title, model, temperature, system_prompt, messages } = payload;
         const { data: conversation, error: convError } = await supabase
           .from('conversations')
           .insert({ user_id, title, model, temperature, system_prompt })
           .select()
           .single();

         if (convError) throw convError;

         // Now save initial messages for this conversation
         const messagesToInsert = messages.map((m: any) => ({
           conversation_id: conversation.id,
           user_id,
           role: m.role,
           content: m.content,
         }));

         const { error: msgError } = await supabase.from('messages').insert(messagesToInsert);
         if (msgError) throw msgError;

         return NextResponse.json({ success: true, conversationId: conversation.id });
       } else if (type === 'addMessageToConversation') {
         const { conversationId, role, content } = payload;
         const { error } = await supabase
           .from('messages')
           .insert({ conversation_id: conversationId, user_id, role, content });

         if (error) throw error;
         return NextResponse.json({ success: true });
       }
       // Add more handlers for update, delete, get history etc.

       return NextResponse.json({ error: 'Invalid operation type' }, { status: 400 });
     } catch (error: any) {
       console.error('Supabase operation failed:', error.message);
       return NextResponse.json({ error: error.message }, { status: 500 });
     }
   }

   export async function GET(req: Request) {
     const cookieStore = cookies();
     const supabase = createRouteHandlerClient({ cookies: () => cookieStore });

     const {
       data: { session },
     } = await supabase.auth.getSession();

     if (!session) {
       return new NextResponse('Unauthorized', { status: 401 });
     }

     const user_id = session.user.id;
     const { searchParams } = new URL(req.url);
     const conversationId = searchParams.get('conversationId');

     try {
       if (conversationId) {
         // Get messages for a specific conversation
         const { data: messages, error: msgError } = await supabase
           .from('messages')
           .select('*')
           .eq('conversation_id', conversationId)
           .eq('user_id', user_id) // Ensure RLS is correctly applied
           .order('created_at', { ascending: true });

         if (msgError) throw msgError;
         return NextResponse.json(messages);
       } else {
         // Get all conversations for the user
         const { data: conversations, error: convError } = await supabase
           .from('conversations')
           .select('*')
           .eq('user_id', user_id) // Ensure RLS is correctly applied
           .order('updated_at', { ascending: false });

         if (convError) throw convError;
         return NextResponse.json(conversations);
       }
     } catch (error: any) {
       console.error('Failed to retrieve chat history:', error.message);
       return NextResponse.json({ error: error.message }, { status: 500 });
     }
   }
   ```

3. **Integrate with LobeChat's Frontend State:**
   This is the most complex part, as it requires modifying LobeChat's existing state management.
   - **Override LobeChat's `localStorage` persistence:** LobeChat uses `localStorage` for its chat store. You'll need to find where the `useChatStore` (or similar) is initialized and where it loads/saves data.
   - **Custom Hooks/Actions:** Create custom hooks or modify existing actions in LobeChat's store to dispatch HTTP requests to your new `/api/chat-history` endpoint instead of directly saving to `localStorage`.

   **Example (Conceptual):**
   Imagine LobeChat has a `useChatStore` that loads/saves data. You'd modify it:

   ```typescript
   // src/store/chat/slices/chat/index.ts (Highly conceptual, actual file path may vary)
   import { StateCreator } from 'zustand';
   import { ChatSlice } from './typing'; // LobeChat's existing types for chat state

   export const createChatSlice: StateCreator<
     ChatState,
     [['zustand/devtools', never]],
     [],
     ChatSlice
   > = (set, get) => ({
     // ... existing LobeChat state and actions

     // Override or extend existing save/load functions
     loadConversations: async () => {
       // Fetch from your Supabase API endpoint
       const response = await fetch('/api/chat-history');
       if (response.ok) {
         const conversations = await response.json();
         // Transform Supabase conversations into LobeChat's internal format
         // Then set the state
         set({ conversationsMap: /* transformed data */ }, false, 'loadConversationsFromSupabase');
       }
     },

     saveConversation: async (conversationData: any) => {
       const userId = get().userId; // Assuming you have user ID in state
       if (!userId) return;

       const response = await fetch('/api/chat-history', {
         method: 'POST',
         headers: { 'Content-Type': 'application/json' },
         body: JSON.stringify({ type: 'saveConversation', payload: { ...conversationData, user_id: userId } }),
       });

       if (response.ok) {
         const { conversationId } = await response.json();
         // Update local state with the new conversationId from Supabase
         // LobeChat might need this ID to reference the conversation later
       } else {
         console.error('Failed to save conversation to Supabase');
       }
     },

     addMessage: async (conversationId: string, message: any) => {
       const userId = get().userId;
       if (!userId) return;

       // First, optimistic update on frontend
       set(state => {
         // ... LobeChat's existing logic to add message to local state
         return state
       }, false, 'addMessageLocally');


       // Then, persist to backend
       const response = await fetch('/api/chat-history', {
         method: 'POST',
         headers: { 'Content-Type': 'application/json' },
         body: JSON.stringify({
           type: 'addMessageToConversation',
           payload: { conversationId, role: message.role, content: message.content, user_id: userId },
         }),
       });

       if (!response.ok) {
         console.error('Failed to save message to Supabase');
         // Handle rollback or error display
       }
     },
     // ... similar changes for updateMessage, deleteConversation etc.
   });
   ```

   This conceptual example highlights that you'll need to delve into LobeChat's specific codebase to implement these changes. Focus on the `useChatStore` and related actions.

---

### Advanced Scenarios

- **LLM API Key Management:** Store user-specific LLM API keys in a Supabase table (with RLS, encrypted columns if sensitive) and retrieve them server-side within `app/api/chat/route.ts` based on the authenticated user's ID.
- **Custom Prompts/Assistants:** Create a `user_prompts` or `user_assistants` table in Supabase and allow users to manage their custom prompts, which can then be loaded into LobeChat.
- **Supabase Edge Functions:** For more complex backend logic (e.g., token counting, moderation before forwarding to LLM), you could deploy Supabase Edge Functions. LobeChat's API routes would then call these Edge Functions.
- **Supabase Storage:** If you plan to add features like file uploads (for RAG with LLMs), Supabase Storage can be used to store these files securely.

---

### Important Considerations

- **Security (RLS):** Always, always, always enable and correctly configure Row Level Security (RLS) on your Supabase tables to prevent unauthorized data access.
- **Server-Side Logic:** For sensitive operations (like saving chat history with user IDs, or handling LLM API keys), ensure that the Supabase interaction happens in LobeChat's Next.js API routes (server-side) to protect against client-side tampering.
- **Error Handling:** Implement robust error handling for all Supabase calls.
- **LobeChat Updates:** Be aware that LobeChat is actively developed. Future updates might require you to re-evaluate and adapt your integration if internal structures change significantly.
- **User Interface:** You'll need to design and implement the user interface for login/signup, managing sessions (logout button), and potentially displaying an indication that history is being saved.

This guide provides a solid foundation. The most challenging part will be carefully integrating your Supabase calls into LobeChat's existing state management and UI logic, as it requires a good understanding of LobeChat's internal architecture. Good luck!
