# Every call allowed, the session still broke the rule

An 80-line Python illustration that goes with the article "AI Got Cheap. Checking Didn't."

It shows one idea: permissions that check one tool call at a time can approve every call in a session that, taken together, breaks the rule. A policy that remembers the session closes the gap, and a search over every possible sequence of calls (up to a small bound) shows the difference.

```
$ python3 sequence_check.py
Per-call policy: 340 sequences searched, 23 distinct rule-breaking sessions
   e.g. refund($150) -> refund($150)  =  $300 refunded, no approval
   ...
Session policy: 340 sequences searched, 0 distinct rule-breaking sessions
```

Rule under test: refunds on one order must never total more than $200 without a manager approval.

This is a teaching toy. It is not AWS Greenlight, it uses no AWS services, and a bounded search is far weaker than a solver-backed proof. It shows why the question "is this call allowed?" is not the same as "can this session ever go wrong?"

No dependencies. Python 3.9+.
