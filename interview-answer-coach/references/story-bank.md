# Story Bank (template)

Replace this file with your own project stories. Record only confirmed facts, and keep three things separate for each story: what you **decided**, what you **executed**, and what was **set above you**. Interviewers for senior roles probe ownership, and the coach uses these notes to frame each answer honestly.

Copy the template below once per story. The example after it is fictional.

---

## <Story title>

- **Context:** the company or product, and why the work mattered
- **Problem or goal:**
- **Scope:** team size, number of products, users, or timeline
- **What I did:**
- **Ownership:**
  - Set above me:
  - I decided:
  - I executed:
- **Result:** numbers if you have them
- **What I'd do differently:**
- **Good for:** the kinds of interview questions this story answers
- **Missing details:** things the coach should ask about

---

## Example (fictional): Checkout page performance fix

- **Context:** a mid-size e-commerce site where mobile checkout conversion was dropping.
- **Problem or goal:** checkout took about 6 seconds to become interactive on mid-range Android phones.
- **Scope:** a 4-person front-end team over 3 weeks.
- **What I did:** profiled the page, found a 400 KB date library and an analytics script blocking the main thread, replaced the library, deferred the script, and split the payment form into its own lazily loaded bundle.
- **Ownership:**
  - Set above me: the quarter's goal of improving mobile conversion.
  - I decided: what to cut and the order to ship the fixes in, starting with the lowest-risk changes.
  - I executed: the profiling, the refactor, and the before-and-after measurement.
- **Result:** time to interactive went from about 6.1 s to 2.3 s, and mobile checkout conversion rose 8% the following month.
- **What I'd do differently:** add a bundle-size budget to CI so the problem can't creep back.
- **Good for:** performance, debugging, measurable impact, prioritization.
- **Missing details:** none.
