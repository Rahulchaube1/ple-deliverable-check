# Testing a deliverable-checking engineering agent on GPT-OSS 120B

As of November 30, 2026, the evaluator has recorded rewards for 11 of the 29 development tasks, including interrupted attempts.

The harness asks the model to identify its deliverables, write them inside the task workspace, then reopen the files before declaring completion. We tested whether that process could finish with GPT-OSS 120B on Groq’s free service. The initial three trials exported a file and received zero reward. A daily token limit interrupted two trials, and a per-minute limit interrupted the third.

| Development task | Official reward | Elapsed time | Input tokens | Output tokens | Exported bytes |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Data-hall MEP routing](./evaluation-results/45348246811.json) | 0.0 | 19m 49s | 112,022 | 58,840 | 10,397 |
| [Data-center site model](./evaluation-results/45370409654.json) | 0.0 | 3m 19s | 19,449 | 4,705 | 1,694 |
| [Offset data-hall MEP routing](./evaluation-results/45598717259.json) | 0.0 | 1m 47s | 7,175 | 4,953 | 14,079 |

The official runner classified all three outcomes as harness failures. All three tasks use automated checks. The artifact checker counted one usable task in each of the first two single-task exports. That count establishes that the output could be collected. None of the runs yielded a positive score or established that the exported design met the engineering requirements. These three trials covered three distinct tasks.

The site-model trial illustrates a practical limit of the preflight test. Groq answered a short request before the trial, then rejected a 5,527-token request when the organization had 177 daily tokens left. A successful preflight showed that the model was reachable, but it did not establish that enough daily quota remained to finish an assignment.

The initial three runs used the [same harness revision](https://github.com/Rahulchaube1/ple-deliverable-check/tree/42ac6a6ad624dd77205657fe696bba5fe8a772a0) and [competition kit revision](https://github.com/google-research/ple/tree/5cf736f8b6e6f28eea71cae52de0c3bedaa88fa2). The linked task records identify the GitHub Actions runs, encrypted evidence artifacts and provider quota observations. No substitute model judge was used in these three trials.

The [paced offset-routing retry](./evaluation-results/45606661815.json) received an official reward of 0.0 using the same harness and automated checks. Groq reported 192,465 of 200,000 daily tokens used when a request needed 7,700. The provider quoted 71.28 seconds for that request and gave no full daily reset timestamp. This fourth trial repeated an existing task. GitHub Actions retained the encrypted evidence and score summary together.

On November 26, the [frame-extension trial](./evaluation-results/45836177124.json) received 0.0 from the official automated checks. The evaluator marked the trial complete with classification `ok`. This was the fourth distinct task measured.

The [medium-voltage conveyance study](./evaluation-results/45848391548.json) received 0.0. The official evaluator classified the outcome as a harness failure. Groq reported 199,058 of 200,000 daily tokens used when the model requested another 8,799. At that point, 24 tasks were unmeasured, with five distinct tasks measured across six trials. All five used automated checks.

On November 27, the [device-takeoff trial](./evaluation-results/46032541689.json) received 0.0 from the official automated checks. The evaluator marked it complete with classification `ok`. Across seven trials, six distinct tasks have measured scores, all zero. At that point, 23 tasks were unmeasured.

The [Division 26 specifications trial](./evaluation-results/46043325885.json) received an official reward of 0.0 and a `harness` classification. Groq rejected a 6,120-token request with 4,428 tokens left in the daily allowance. The provider gave a retry interval for that request and did not report a full daily reset time. All seven measured tasks used official automated checks and scored zero. At that point, 22 tasks were unmeasured.

On November 29, the [heat-rejection life-cycle cost trial](./evaluation-results/46268359942.json) completed with classification `ok` and received 0.0 from the official automated checks. At that point, all eight measured tasks had scored zero.

The [cooling-water flush plan trial](./evaluation-results/46275386333.json) returned 0.0 with classification `harness`. Groq reported 199,147 of 200,000 organization-wide daily tokens used and rejected a request for 9,353 tokens. A permission diagnostic also appeared during the run. Its contribution to the failure is unresolved. This attempt records a harness failure and leaves performance on the task undetermined. The separate heat-rejection trial completed its checks and scored 0.0. Across the 29 development tasks, nine have recorded rewards, including interrupted attempts, and twenty have no recorded reward.

On November 30, the [wind-diaphragm shear trial](./evaluation-results/46451350815.json) completed the official automated checks and received 0.0 with classification `ok`. Nineteen tasks still have no recorded reward.

The [seismic-diaphragm shear trial](./evaluation-results/46464108269.json) ended with a recorded reward of 0.0 and classification `harness`. Groq rejected a 6,388-token request with 6,336 tokens left in the daily allowance. A permission diagnostic also appeared. This interruption leaves task performance undetermined. The encrypted evidence upload succeeded. Across 12 trials on 11 distinct tasks, four tasks completed the automated checks and scored 0.0. Seven have only interrupted results, and 18 have no recorded reward. No model judge was used in these trials.
