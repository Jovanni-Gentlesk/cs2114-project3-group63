# ServiceFlow — Deliverable 5: Final Build & Lightning Demo

**CS 2114 · Software Design & Data Structures · Fall 2026**  
**Team:** Jovany Velazquez, Joey Gentlesk, and Noah Bierman  
**Repository:** https://github.com/Jovanni-Gentlesk/cs2114-project3-group63

ServiceFlow helps a small service business manage requests from booking through payment. A business owner can see who is waiting, which job is active, how much money has been collected, and which customers still owe a balance.

## Compile and run

Extract the project ZIP. In VS Code, select **File → Open Folder** and open the folder containing `src`, `lib`, and `run-serviceflow.cmd`. Select **Terminal → New Terminal** and run the command for the task you want.

| Task | Windows PowerShell command |
| --- | --- |
| Compile and launch the desktop GUI | `.\run-serviceflow.cmd gui` |
| Compile and launch the console | `.\run-serviceflow.cmd` |
| Compile and run all JUnit tests | `.\run-serviceflow.cmd test` |
| Run the standalone model demonstration | `.\run-serviceflow.cmd model` |

The Windows launcher downloads its Java runtime on the first run and requires an internet connection for that step. If desktop Java 17 or newer is already installed, `java -jar ServiceFlow.jar` opens the packaged GUI directly.

On Linux or macOS with Java 17 or newer, run `bash test-serviceflow.sh` to compile the source and execute the tests. Then run `java -cp out serviceflow.controller.ServiceDesk` for the GUI or `java -cp out serviceflow.controller.ServiceController` for the console.

## Features

| Feature | How it works |
| --- | --- |
| Add a service request | Enter the customer, service description, estimated hours, hourly rate, and materials cost. Each job receives a unique ID. |
| Manage the waiting queue | New requests enter the back of a linked FIFO queue. Starting a job selects the oldest waiting request. Only one job can be active at a time. |
| Complete and bill a job | Completing the active job moves it into history. Its bill is estimated hours × hourly rate + materials cost. |
| Track payments | The dashboard shows total cash collected and the outstanding balance across completed jobs. |
| Autosave and restore — D4 change | Successful changes trigger a save. Reopening the same session restores waiting order, active work, history, balances, templates, and the next job ID. |
| Desktop GUI — D5 stretch goal | The Swing interface organizes work into Waiting queue, Active job, Job history, and Templates tabs. |
| Recurring job templates — D5 stretch goal | Select a job and click **Save as template**. For the next booking, select the template and click **Queue repeat job**. The new visit receives its own ID and bill. |
| Partial payments — D5 stretch goal | In **Job history**, select a completed job and click **Record payment**. A $40 payment against a $115 bill leaves $75 outstanding. The job becomes paid when the balance reaches zero. |

## Design and separation of concerns

`LinkedQueue<T>` implements the waiting line using linked nodes. Adding a request updates the tail. Starting the next request removes the head. Both queue operations take constant time.

`Job` holds a validated snapshot of a request and calculates its cost. `ServiceManager` owns the queue, active job, history, templates, and balances. It decides whether an operation is valid. For example, it rejects a payment larger than the remaining balance before changing the amount collected.

The console uses `ConsoleView` for prompts and output and `ServiceController` to connect user input to the model. The desktop uses `ServiceDesk` to display Swing components and handle button clicks. Clicking **Start next job** calls the same `ServiceManager.startNextJob()` method used by the console. FIFO order therefore comes from the model regardless of which interface the owner opens.

## Saved data

ServiceFlow saves to `serviceflow-data.tsv` in the working folder. Use one running instance per save file. To start a separate demonstration session, run `java -jar ServiceFlow.jar demo-session.tsv`. Reopen with the same command to restore that session.

The final build reads Deliverable 4 files and writes version 2 files containing templates and installment totals. Keep a backup of the original save if you plan to reopen it with the D4 build.

Loading validates the entire file before replacing the current session. If the app encounters a damaged file at startup, it displays a warning and disables autosave for that run. During a normal save, the model writes a temporary file and atomically replaces the previous save. If saving fails, the app reports the failure and retains the changes in memory.

## Testing

The final Linux test run completed **49 tests with 49 passing and none skipped**.

| Test file | What it verifies |
| --- | --- |
| `JobTest.java` | Request validation, cost calculation, rounding, and boundary values |
| `LinkedQueueTest.java` | FIFO order, empty queues, interleaved operations, and iteration |
| `ServiceManagerTest.java` | Job transitions, invalid operations, payment totals, and clearing the waiting queue |
| `ServiceControllerTest.java` | Console interactions and recovery from invalid input |
| `PersistenceTest.java` | The D4 model methods `saveJobs()` and `loadJobs()`, including round trips and rejection of damaged files |
| `AutosaveTest.java` | Console autosave, restart behavior, and save failures |
| `RepeatAndPaymentTest.java` | Reusing a template after restart, restoring installments on a D4 bill, rejecting overpayment, and settling the exact remaining balance |

The JUnit result covers model and console behavior. The Windows launcher and visual GUI workflow still need a desktop walkthrough.

## Three-minute live demo

1. Open a demo session with Ana first in line and Luis second. Enter Ana’s job as 2 hours at $50 per hour plus $15 in materials. Save her request as a template.
2. Click **Start next job**, then **Complete job**. Ana’s bill is $115, and Luis is now first in line.
3. In **Job history**, try to record a $120 payment. Show that the app rejects it and the bill stays at $115. Then record $40. The dashboard shows $40 collected and $75 outstanding.
4. Close and reopen the same session. Show that the $75 balance and Luis’s queue position were restored. Open **Templates** and queue Ana’s next visit. It receives a fresh ID and joins the line behind Luis.

## Attribution

The names below carry forward the group’s published D4 attribution. The work column identifies the code in each file. Before submission, each member should record their specific hands-on contribution, including any D5 revisions.

| Class or test file | Contributor listed in D4 | Work represented |
| --- | --- | --- |
| `Job.java` | Joey Gentlesk | Request fields, validation, status snapshots, and quote calculation |
| `LinkedQueue.java` | Joey Gentlesk | Linked FIFO queue, size tracking, and iteration |
| `LinkedQueue.Node<T>` | Joey Gentlesk | Nested node storing each entry and its next link |
| `ServiceManager.java` | Jovany Velazquez | Job transitions and D4 persistence. D5 extends the model with templates, installment balances, and version 2 storage. |
| `ServiceController.java` | Noah Bierman | Console actions, startup restore, autosave, and failure handling |
| `ConsoleView.java` | Noah Bierman | User prompts, job formatting, and console messages |
| `ModelDriver.java` | Jovany Velazquez | Standalone demonstration of model operations |
| `ServiceDesk.java` | D5 contributor to confirm | Swing dashboard, action handlers, template controls, and payment entry |
| `JobTest.java` | Joey Gentlesk | Job validation, getters, rounding, and boundary tests |
| `LinkedQueueTest.java` | Joey Gentlesk | Queue order, interleaved operations, empty cases, and iteration tests |
| `ServiceManagerTest.java` | Jovany Velazquez | Job transitions, invalid operations, queue clearing, and totals tests |
| `ServiceControllerTest.java` | Noah Bierman | Console interaction and invalid-input recovery tests |
| `PersistenceTest.java` | Joey Gentlesk | Model save/load, session round trips, and corrupted-file tests |
| `AutosaveTest.java` | Jovany Velazquez | Console autosave, restart, and failure behavior tests |
| `RepeatAndPaymentTest.java` | D5 contributor to confirm | Template reuse and partial-payment regression tests across restarts |

## GenAI use since Deliverable 4

We used ChatGPT to draft the Swing GUI and connect its buttons to the existing model. It also drafted the recurring-template and partial-payment changes, updated the save format and launcher, and added tests for restoring templates and payment balances. ChatGPT compiled the code, ran the JUnit suite, and helped prepare the final presentation and README.

One specific request was to add a modern GUI while preserving the original components. The resulting desktop interface uses the existing `ServiceManager` and linked queue. The test suite helped verify that the original console and persistence behavior continued to work after those additions.

##
