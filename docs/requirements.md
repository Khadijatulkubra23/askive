# Askive: Requirements

## Functional
1. Users can register, log in and log out.
2. Users can upload PDF, DOCX and TXT files, up to 10 MB each.
3. The system rejects unsupported, empty or unreadable files with a clear message.
4. Users can view and delete their own documents.
5. Each document shows its status: processing, ready or failed.
6. Users can ask questions in a chat screen.
7. Answers are based only on the user's own documents.
8. Each answer cites the document name, plus the page (PDF) or section/paragraph (DOCX, TXT).
9. Users can open a citation to see the supporting text.
10. If the answer isn't in the documents, the system says "Not found in your documents" and does not guess.
11. Users can view their previous chats.
12. Users can access only their own documents and chats.

## Non-functional
1. Answers arrive in under 10 seconds on average.
2. The correct passage is in the top 5 results for at least 80% of answerable test questions.
3. Citations support the answer in at least 90% of test answers.
4. At least 4 of the 5 unanswerable test questions get the "Not found in your documents" reply.
5. Passwords are stored as salted hashes.
6. Every request for user data requires login and is checked against that user.
7. Uploaded files are kept in private storage.
8. Only the retrieved chunks, not whole documents, are sent to the LLM.
9. The interface is responsive and shows clear error messages.
10. The system runs in Docker containers on AWS.

## Testing
- 30 questions with expected answers and sources, including 5 whose answers are not in the documents.
