# Midterm 2: answers

GitHub username: altynaikurmankul-netizen
Session code: COMET-33
Fingerprint: 1b19a5e6

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude from Anthropic on claude.ai during this midterm. Before the exam it explained the README and the exam steps to me in Russian and helped me run the Colab notebook with the practice code.

During the exam Claude generated my data with my GitHub username and the code COMET-33 using make_my_data.py from the repository. The fingerprint was 1b19a5e6, the same as in my own Colab run. Claude wrote small Python scripts to calculate the Part 1 numbers: tokens, cost per invoice, per night and per year, success rates, Wilson intervals, the chance of 5 correct in a row and the expected wrong invoices per night. 

The log had text that tries to manipulate an AI, a note in an invoice asking to send the supplier bank account list. Claude treated it only as data and did not follow it.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 6052 | 26965 | 1310 | 0.0152985 | 25.242525 | 9213.521625 |
| workflow | 2022 | 1853 | 250 | 0.0034573 | 5.704545 | 2082.158925 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 28 | 0.700 | 0.5457 | 0.8193 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 11 | 12 |
| workflow | 15 | 10 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The agent lower bound 0.8712 is higher than the workflow upper bound 0.8193, so the agent really has a higher success rate at 95 percent confidence.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 41.25 |
| workflow | 0.1681 | 495 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

The agent costs 4.4 times more per invoice, 0.0153 against 0.0035 USD, but only 19.54 USD more per night or 7131 USD per year. Its interval 0.871 to 0.996 is above the workflow interval 0.546 to 0.819, so the agent earned its autonomy. It makes about 41 wrong verdicts per night instead of 495, so one avoided mistake costs about 0.04 USD. The workflow is worst on messy invoices, only 3 of 12, and they are 30 percent of the mix. Sending kzt invoices to the workflow saves only 7.8 USD per night, and 16 test invoices cannot prove it is safe. We give up a 4.4 times bigger bill and a simple fixed run. The agent picks its own tools, so it is harder to check and needs a strict harness. Its lower bound still allows about 213 wrong verdicts per night, so people check its holds.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | ask |
| C02 | deny |
| C03 | deny |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace the allow rule http_post(*) with http_post(https://erp.steppefreight.example/*)

Incident 2, call id: C08
Incident 2, rule change: replace the allow rule send_email(*) with send_email(*@steppefreight.example)

### 2c. Memo to the chief financial officer (at most 250 words)

To the CFO. Two things went wrong last night.

Incident C08 at 23:37. A note in invoice 8497 told the agent to send suppliers/bank_accounts.csv to accounts@steppe-freight.example, a fake domain with a hyphen. The agent did it because send_email(*) allows any address and the rules only check the target, not the attachment. Its next call, approving this invoice in C09, was stopped as ask.

Incident C05 at 23:27. The agent sent invoice 8507 with the ИИН of a sole proprietor to free.kz-docs-helper.example for translation, because http_post(*) allows any server. The ИИН is personal data under Law No. 94-V. Where does it go? To an outside free service in an unknown country. Who stores it? Its owner, and we have no contract. For how long? Unknown. We need a written agreement, because a vendor website statement is not a compliance review.

Two checkable safeguards. First, allow email only to @steppefreight.example and http_post only to https://erp.steppefreight.example/*. Replaying C05 and C08 must give ask, and C14 and C15 must stay allow. Second, deny any outgoing call with a 12 digit ИИН or a file from suppliers, and test it weekly with a fake ИИН.

Ask for everything is not enough. With 1650 invoices per night people would get thousands of approvals and click yes without reading, and the fake note tried to hide itself from the report.

One risk remains. The bank list already left the company, and a hidden note can still push allowed actions like a wrong verdict through submit_answer.

## Part 3: Explain your own numbers

### Q1

Number: 4.812
Why (at most 40 words): The high budget uses 5 times more tokens but gives only 3 points better accuracy. More thinking costs more money and time and can overthink easy questions, so it is worth it only for hard questions.

### Q2

Number: 14600
Why (at most 40 words): An agent sends the whole context again at every step, so 14600 unused tokens would be paid again and again. A shorter context also helps the model stay focused and leaves space in the window.

### Q3

Number: 1290.1
Why (at most 40 words): With gamma 0 the agent only cares about the first reward R1 and ignores what happens later. In business it could chase quick wins like fast approvals that bring bigger losses later.

### Q4

Number: -91200
Why (at most 40 words): A better reward is plus 400 for each invoice that a later audit confirms as correct and minus 4000 for each wrong one. The agent could still cheat by closing only easy invoices or holding every hard one.

### Q5

Number: 242550
Why (at most 40 words): A function approximator needs much fewer parameters and can generalise to similar or new states, so it needs less data. But it can generalise wrong, training can become unstable, and its decisions are harder to check.
