# Contributor Guide for Data Napkin Math

Thank you for your interest in contributing to Data Napkin Math! There are three main ways you can get involved and help improve this project: 

1. Google Form: Submit suggestions via a Google form [here](https://forms.gle/5AB1gK99fdbSFeMx7).
2. Open a GitHub Issue [here](https://github.com/nickmvincent/data_napkin_math/issues) with your thoughts.
2.  **Pull Requests via GitHub**: Edit or add files to the `data` directory run `node src/buildSite.ts` to validate that your edits meet the schema requirements and that you calculations are runnable, and then submit your changes as Pull Request.

If you are comfortable with git and GitHub, you are encouraged to contribute directly by editing the data files used by the web application. This will ensure your changes are reviewed, merged, and become part of the project history.

### Steps to Contribute via GitHub

1. **Fork the Repository**: Start by forking the project repository to your own GitHub account.
2. **Clone Your Fork**: Clone your fork to your local machine to make changes.
   ```
   git clone https://github.com/your-username/data-napkin-math.git
   ```
3. **Edit content in `data`.
4. **Commit Your Changes**: Commit your changes locally with a clear commit message.
   ```
   git commit -am "Updated estimated dataset size in tokens for AI-Model-1000"
   ```
5. **Try to build the site**: Run `node src/buildSite.ts`
6. **Push and Create Pull Request**: Push your changes to your forked repository and create a pull request (PR) against the original repository.

## Option 2: Open a GitHub issue

If cloning the repo and submitting a PR seem a bit too high friction, you can also suggest changes via a GitHub issue. For now, provide as many details as possible. In the future, we may provide a required template for making changes via Issues.

## Option 3: Leave Comments in a Google form

If you are less familiar with GitHub or prefer a simpler way to contribute, you can send us comments via a Google form.

Note: If you want to receive credit for your contributions, please include contact info and a username or identifier (e.g. a GitHub handle, a Twitter handle, etc.) 

## Naming Scheme for Variables

To ensure consistency and clarity across our dataset, we use a specific naming scheme for variables. Each variable name follows this format: description__specific_entity__unit. This format helps make the variable's purpose, the context, and the units of measurement clear at a glance. 

Here are some examples:

- total_tokens__llama3__tokens: Represents the total number of tokens used in the Llama3 dataset.- yearly_revenue__openai__dollars: Refers to the yearly revenue of OpenAI in dollars.
- average_tokens_per_contribution__redpajama__tokens_per_contribution: Represents the average number of tokens per contribution in the RedPajama dataset.

See [Data Schema](Data-Schema) page for more information.

## Questions or Feedback?

If you have questions about contributing or if you need more information, feel free to reach out via the GitHub issues page. We appreciate all forms of contribution and feedback, and we're excited to collaborate with you!

Thank you for helping to make Data Napkin Math better!