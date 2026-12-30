## Hello, I am Prabhu Rangaraju

Welcome, and thank you for stopping by. I am an Independent Researcher, and I have worked in data science since August 2014. I study a simple question. When a benchmark or an AI judge gives a score, how much of that score rests on answers that hold up when they are checked again?

The tools below help answer that question with evidence that other people can inspect and share. Each package keeps its own code, version, release record, and citation.

## Paper

* **Closing the Loop: Stage-Wise Evaluation, Failure Localization, and Verified Repair for Text-to-SQL Agents**, with Ramesh Kumar Nanjundappan as equal first author. Accepted to SCSN-AI 2027, a workshop held with IEEE ICSC 2027. The paper will be presented from February 1 to February 3, 2027. I will add the proceedings link and DOI here after they are published.

## Released tools

### One front door for the evaluation family

* [evalcheckverse](https://pypi.org/project/evalcheckverse/) on PyPI, version 0.1.4. One install brings in benchtruthai, parseaudit, and detectaudit. The all option also brings in faithcheck-ai, and cueaudit on Python 3.11 and 3.12. The umbrella merges nothing, and each member should be cited by its own name and version.

### Evaluation checks

* [benchtruthai](https://pypi.org/project/benchtruthai/) on PyPI, version 0.1.6. It scores optimization modeling answers against audited reference answers. In the audit behind it, 13 of 109 audited reference answers were flagged: 5 confirmed errors, 1 disputed case, and 7 cases where the text does not say if the answer must use whole numbers. Those 7 are unresolved, not confirmed errors. Another 21 had gaps in the problem text and 1 was withdrawn. Those are counted apart.
* [parseaudit](https://pypi.org/project/parseaudit/) on PyPI, version 0.1.0. It rescores saved model answers under stated extraction rules, so readers can see how the score changes from one rule to another.
* [detectaudit](https://pypi.org/project/detectaudit/) on PyPI, version 0.1.0. It checks whether a detector verdict holds when the same text is scored again or lightly edited, and it reports where scores stay stable and where they flip.
* [cueaudit](https://pypi.org/project/cueaudit/) on PyPI, version 0.1.4. It checks multiple choice benchmark items for writing flaws, including cues that may give away the answer, before any model is tested.
* [faithcheck-ai](https://pypi.org/project/faithcheck-ai/) on PyPI, version 0.1.2. It checks whether a generated answer is supported by the source text it claims to rest on. It is a screening signal, not a final truth verdict.
* [evallineage](https://pypi.org/project/evallineage/) on PyPI, version 0.1.0. It reconciles which evaluation units were completed, so retries, resumed runs, and shuffled records do not quietly count the same unit twice or lose it.
* [judgeaudit](https://CRAN.R-project.org/package=judgeaudit) on CRAN, version 0.1.0, released December 20, 2026. It is an R package for audits that compare an AI judge with human labeled answers. It helps you plan how many human labels you need and then measure how well the judge agrees with them.

### Data and validation checks

* [foldcert](https://pypi.org/project/foldcert/) on PyPI, version 0.1.0. It checks whether a grouped validation split can meet stated rules. When it can, it returns a split that works. When it can prove that no split works, it gives a clear reason. When it cannot decide within its search limits, it says so.
* [nullcontract](https://pypi.org/project/nullcontract/) on PyPI, version 0.1.0. It applies one stated policy for missing values across pandas, Polars, and SQL, and it refuses, by name, an encoding that would turn a present NaN into a missing value.

## Open source work

My contributions have been merged in Every Eval Ever and in the Web Platform Tests project. I am also a member of two W3C community groups, one on machine learning and one on data privacy. I am grateful to the maintainers and reviewers who took the time to read and improve this work.

## Background

I hold a Master of Science in Information Systems with a Statistics minor from Iowa State University, earned in 2014, and a Bachelor of Engineering in Electrical and Electronics Engineering from Anna University, earned in 2008.

## Find me

* ORCID: [0009-0009-1861-1401](https://orcid.org/0009-0009-1861-1401)
* LinkedIn: [prabhu-r-743302a](https://www.linkedin.com/in/prabhu-r-743302a)
* Email: prabhu [dot] evals [at] gmail [dot] com

Thank you again for visiting. If one of these tools helps your work, I would be glad to hear about it through the issue tracker of that project. Clear reports, corrections, and questions are all welcome.
