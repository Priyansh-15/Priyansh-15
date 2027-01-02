## Hey, I'm Priyansh 👋

I'm a **Software Engineer II at Thales**, working on distributed systems, developer infrastructure and applied AI.

I like figuring out how things work under the hood. Most of my side projects start with a problem I've run into myself, so I'm usually their first user.

[Portfolio](https://priyansh-15.github.io/) · [Résumé](https://drive.google.com/file/d/1eQ1Kpk4iCxpiRDX51FEXSFa7egDshbyl/view) · [LinkedIn](https://www.linkedin.com/in/priyansh-sharma-bb4095216/) · [Email](mailto:15priyansh13.2001@gmail.com)

## What I'm building

**[DevBrain](https://github.com/Priyansh-15/devbrain)** — Which files should a coding agent read first? [Run the Python demo](https://github.com/Priyansh-15/devbrain#reproduce-a-deliberate-miss) to see why a keyword search for “time since launch” misses `elapsed(start, now)`.

**[TraceLens](https://github.com/Priyansh-15/tracelens)** — Two simulated checkouts succeed. One takes 60 ms, the other 200 ms. [Replay both in Java](https://github.com/Priyansh-15/tracelens#replay-two-requests) to see where the extra 140 ms went.

<a href="https://github.com/Priyansh-15/tracelens#replay-two-requests">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/tracelens-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/tracelens-light.png">
    <img src="./assets/tracelens-light.png" width="100%" alt="Two simulated checkouts succeeded in 60 ms and 200 ms. A 100 ms timeout and 40 ms wait account for the difference. Replay the example in TraceLens.">
  </picture>
</a>

<details>
<summary><strong>Did the store reserve the item twice?</strong></summary>

The [client trace](https://github.com/Priyansh-15/tracelens/blob/main/spans.tsv) can't tell us. The first request might never have reached the store, or the store might have reserved the item before the reply got lost. I'd check the server's reservation records for that checkout.

[Inspect the tests](https://github.com/Priyansh-15/tracelens/blob/main/TraceLensTest.java) · [Next experiment](https://github.com/Priyansh-15/tracelens/blob/main/START_HERE.md)

</details>

**More local demos** · [LeapCue](https://github.com/Priyansh-15/LeapCue#run-the-demo) groups duplicate job listings, [ThenTree](https://github.com/Priyansh-15/thentree#try-it-locally) traces journal corrections, [Dayforth](https://github.com/Priyansh-15/dayforth#run-the-scheduling-example) fits study sessions into a changing day and [SolveSync](https://github.com/Priyansh-15/solvesync#try-a-round-trip) turns contest solutions into notes.

## Some things I've worked on at Thales

- **[Distributed billing](https://priyansh-15.github.io/work/distributed-billing/)** — I built a **Java** pipeline that tracks worker progress in **Cassandra**. In a QA test covering 12 months of usage, it processed **over 1 million events in 2 minutes 17 seconds**.
- **[Workflow orchestration](https://priyansh-15.github.io/work/order-scheduler/)** — After investigating recurring incidents, I separated planning from execution so interrupted jobs could resume from saved state.
- **[Code intelligence](https://priyansh-15.github.io/projects/#code-intelligence)** — I combined vector search in **Qdrant** with code relationships in **Neo4j** to help coding agents find relevant context. **20+ engineers** used the tools across **10 repositories**.

**Previously** · Software Engineer I at Thales, with earlier internships at Thales and Vinsol.

## Earlier work and interests

In college, I built [Steganography Tools](https://github.com/Priyansh-15/Steganography-Tools) to hide messages in images, text, audio and video. I also [wrote about](https://priyansh15.medium.com/how-do-google-maps-actually-build-a-3d-environment-street-view-algorithm-explanation-1b64b7904c53) how my [3D reconstruction tool](https://github.com/Priyansh-15/3-D-Image-Build-from-Multiple-Images) turns a circle and two rectangles into a cylinder.

Outside work, I follow Formula 1 and solve contest problems in **C++**. My accepted code rarely tells me where I got stuck, so I’m building SolveSync to keep [the mistake alongside the solution](https://github.com/Priyansh-15/solvesync/blob/main/P101.md).

[Contest results](https://priyansh-15.github.io/achievements/#record) · [Codeforces](https://codeforces.com/profile/Priyansh_15) · [LeetCode](https://leetcode.com/u/Priyansh_15/) · [All coding profiles](https://priyansh-15.github.io/coding-profiles/)

If you're working on code search or debugging a tricky retry, [I'd love to compare notes](mailto:15priyansh13.2001@gmail.com).
