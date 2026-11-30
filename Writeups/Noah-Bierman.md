Noah Bierman's Individual Writeup

Our original spec had separate Save and Load options. In D4, we added autosave after successful changes and restored the session on startup, so users could come back to the same queue and unpaid bills. In D5, we added a desktop interface, templates for repeat jobs, and partial payments that show how much is still owed.

In Week 10, I thought separation of concerns mostly meant splitting code into different classes. Now I think about which class should make each decision. For example, ServiceManager rejects payments above the remaining balance, and the screen shows the error. We could test that rule without opening the app. We also reused the existing queue code for the Start next job button.

Autosave showed me how much ServiceManager was doing. It handled jobs, payments, and save files. If I redrew the design, I’d give saving and loading their own class. I’d also show how a failed startup load disables autosave for that session to protect the existing file. MVC took extra work when users needed to fix one answer. In D4, entering more than 168 estimated hours sent them back to the menu. We kept the limit in Job, and the D5 form shows the error and keeps their answers so they can fix just the hours.

Across all three projects, I used GenAI to outline ideas, brainstorm tests, and check my understanding. By Project 3, I was asking more specific questions about what could go wrong. For autosave, that meant testing whether a normal file would load and whether a failed load would leave the original file untouched.
