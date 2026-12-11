# Thiago Peñaloza

I build AI applications and test how language models handle code, tools, and incomplete instructions. I’m based in Porto Alegre, Brazil, and I work in English and Portuguese.

At [Kation](https://kationcorp.com), I’m building [Aviss](https://aviss.app), an iOS app that turns a goal into milestones and a weekly check-in. Previously, I worked on 20+ AI training and evaluation projects at Scale AI as a contributor and technical reviewer.

## Can a model spot what a grading rubric leaves out?

I built [Lacuna](https://github.com/ThiagoPenaloza/lacuna-rubric-partner-eval) for the micro1 Eval Hackathon to explore that question. The benchmark has six synthetic tasks and 24 offline Python tests.

In a small local run, Qwen2.5 7B followed the response format in all six cases. Only two passed every automated content check. [One date-parsing example](https://github.com/ThiagoPenaloza/lacuna-rubric-partner-eval/blob/main/results/english_qwen2.5_7b/code_05.json) exposed a weakness in the grader itself. The model described both required behaviors, but the wording fell outside the patterns the grader recognized.

[Grader](https://github.com/ThiagoPenaloza/lacuna-rubric-partner-eval/blob/main/eval/metagrader.py#L73) · [Tests](https://github.com/ThiagoPenaloza/lacuna-rubric-partner-eval/blob/main/eval/test_metagrader.py) · [Failure analysis](https://github.com/ThiagoPenaloza/lacuna-rubric-partner-eval/blob/main/results/english_qwen2.5_7b/provisional_review.md) · [Video walkthrough](https://youtu.be/HlK4SMBlTt8)

## Other projects

- **Industrial voice assistant** — Our team placed third at the UNMUTE AI Hackathon. We built a voice prototype that helps technicians investigate equipment faults using simulated factory data. I delivered the final pitch.
- **[FURIA · Know Your Fan](https://github.com/ThiagoPenaloza/furia-know-your-fan)** — I built a fan onboarding prototype for a developer challenge using Next.js, MongoDB, social sign-in, and AWS document analysis.

I’m open to remote AI engineering, model evaluation, and software engineering roles from Brazil. [Connect on LinkedIn](https://www.linkedin.com/in/thiago-penaloza-a3aa691b8/).
