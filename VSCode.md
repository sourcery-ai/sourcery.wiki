- Installation

    **New Users - Creating Your Sourcery Account**

    If this is your first time using Sourcery you'll need to set up a Sourcery account. You can create an account with your GitHub account, Google account, or your email address.

    **Installing the Sourcery Plugin**

    ![VS Code Installation](images/Sourcery_Installation_VS_Code.gif)

    - Select the VS Code Preferences menu and select Extensions (typically `Ctrl Shift X` or `Cmd Shift X` as a shortcut)
    - Search for Sourcery in the extension marketplace and click Install
- Getting Started

    **Adding the Sourcery Token**

    Sourcery needs a token to run in VS Code. To get your token, just log into your Sourcery account and copy the token on the page.

    Then:

    ![Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Token_VS_Code.gif](Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Token_VS_Code.gif)

    - Select the VS Code Preferences menu and select Extensions (typically `Ctrl Shift X` or `Cmd Shift X` as a shortcut)
    - Search for Sourcery,  click onto the settings icon, and select Extension Settings
    - Paste in the token

    **Seeing your first refactoring suggestion**

    Sourcery will run in the background whenever you're working on a Python file. When Sourcery detects a refactoring opportunity it will underline the first line of code it recommends that you change. Hover over the underlined line to get an explanation of the change along with a diff of the proposed changes to your code.

    To accept a suggestion you can:

    - Press the quickfix shortcut (typically `Ctrl .` or `Cmd .`) when you have selected the underlined line and then choose to apply the refactoring
    - Click on the lightbulb icon next to the underlined line and then select to accept the refactoring
    - Click into the Problems menu, right click on the suggested refactoring, and select the suggested change.

        ![Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_3_Ways_to_Refactor_VS_Code.gif](Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_3_Ways_to_Refactor_VS_Code.gif)

    If you aren't immediately seeing refactorings in a file you're working on you can also try out our **Sourcery Demo File** to see examples of the different things Sourcery can do and to get used to working with Sourcery.

- How To
    - Accept a Suggestion

        To accept a suggestion you can:

        - Press the quickfix shortcut (typically `Ctrl .` or `Cmd .`) when you have selected the underlined line and then choose to apply the refactoring
        - Click on the lightbulb icon next to the underlined line and then select to accept the refactoring
        - Click into the Problems menu, right click on the suggested refactoring, and select the suggested change.

            ![Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_3_Ways_to_Refactor_VS_Code%201.gif](Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_3_Ways_to_Refactor_VS_Code%201.gif)

    - Disable Sourcery on a File or Path

        We know there might be files or paths you don't want Sourcery to refactor - especially things like third party libraries. If you want Sourcery to ignore these you can add a file or a path to the ignore section in the `.sourcery.yaml` file in your project directory like this:

        ```
        ignore:
          - data/*
          - .venv/*
          - '*_test.py'  # Note that any strings beginning with * must be quoted
        ```

    - See Quality Metrics

        Sourcery gives every one of your functions a quality score on 4 different metrics:

        - **Complexity**
        - **Method Length**
        - **Working Memory**
        - **Overall Quality**

        To see the metrics for any function, simply hover your mouse of the line defining the function and the Sourcery metrics will pop up. Each metric will have a numeric score, along with a quick qualitative guide ranging from bad to excellent.

        ![Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Metrics_VS_Code.gif](Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Metrics_VS_Code.gif)

        Sourcery will also automatically flag functions with too low of an overall quality score in the Sourcery window. By default this is set for functions with a quality score under 25%, but you **can configure this**.

    - Skip a Suggestion

        Sometimes you might see a Sourcery suggestion you don't want to accept. You can ignore these suggestions in one of three ways:

        - Add a comment `#sourcery-skip` to a function to skip all reactorings for that function
        - Add a comment `#sourcery-skip <refactoring-id>` to a function to skip the specific refactoring in that function. A full list of refactorings and their IDs are available **here**.
        - Select `Skip Suggested Refactoring` from the drop down menu when you press the quickfix shortcut or click on the lightbulb icon.

            ![Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Skip_VS_Code.gif](Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Skip_VS_Code.gif)

- Advanced Usage

    There are more advanced ways you can improve your code with a **Sourcery Pro** or **Sourcery Team** subscription:

    - Full Project / Multi-File Code Review

        You can have Sourcery review multiple files, a folder, or an entire project at once:

        - Right click on the folder or file you're interested in.
        - Hover over the Sourcery menu item and select "Scan with Sourcery"
        - Suggestions will appear in the Problems window

            ![Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Full_Project_Scan_VS_Code.gif](Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Full_Project_Scan_VS_Code.gif)

    - Method Extraction

        Sourcery will automatically detect opportunities for repeated or nearly repeated sections of code within a function to be extracted out into their own methods. When these refactorings are suggested the new methods will be given a generic name based on the function it was extracted from and you can easily rename it.

        ![Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Extract_Method_VS_Code.gif](Documentation%20V2%20653f39d5d98a485c98b8204baaba1038/Sourcery_Extract_Method_VS_Code.gif)

    - Duplicate Code Detection (Beta)

        Sourcery can help you find duplicate sections of code across your project.

        - Right click on a folder in the Explorer window
        - Hover over the Sourcery menu item and select "Detect clones"
        - A list of duplicate and near duplicate sections of code will appear in the Problems window.
- Configuration and Customisation

    Sourcery reads its configurations from the `.sourcery.yaml` file in your project directory. The config file uses YAML syntax. If you are new to YAML see "**Learn YAML in 5 minutes**".

    **Default Settings:**

    If you don't have a `.sourcery.yaml` file set for your project, or if you don't have a value for a particular setting, then Sourcery will use the following defaults:

    ```
    ignore: []

    refactor:
      skip: []

    metrics:
      quality_threshold: 25.0

    github:
      labels: []
      ignore_labels: [sourcery-ignore]
      request_review: author
      sourcery_branch: sourcery/{base_branch}
    ```

    **Ignore:**

    These are paths or files that Sourcery will always ignore and won't make suggestions for. Add files to the ignore list following this structure:

    ```
    ignore:
      - data/*
      - .venv/*
      - '*_test.py'  # Note that any strings beginning with * must be quoted
    ```

    **Refactor.Skip:**

    You may not want Sourcery to make specific types of refactorings anywhere in your code. If you don't want a specific type of refactoring you can add the refactoring id to the Refactor.Skip section of the configuration file. A full list of refactorings and refactoring id's are available **here**.

    ```
    refactor:
      skip:
        - assign-if-exp
        - de-morgan
    ```

    **Metrics.Quality_Threshold:**

    This setting is for IDE usage only:

    Sourcery will **flag functions** in your IDE that fall below a certain quality score. By default this is set to 25% (25.0), but can easily be adjusted by changing the threshold in the configuration file. If you never want Sourcery to flag functions for low quality you can set the configuration to 0.0.

    ```
    metrics:
      quality_threshold: 25.0
    ```

    **GitHub.Ignore_Labels:**

    This setting is for GitHub usage only:

    If you want Sourcery to ignore certain PRs you can give them a label and add that label to this list. By default, Sourcery will ignore any PRs tagged with `sourcery-ignore`

    ```
    github:
      ignore_labels:
        - sourcery-ignore
    ```

    **GitHub.Labels:**

    This setting is for GitHub usage only:

    Add labels to this setting to tag any new PRs that Sourcery creates. This can be especially useful to tell other automation tools to ignore Sourcery PRs.

    ```
    github:
      labels:
        - build-ignore
    ```

    **GitHub.Request_Review:**

    This setting is for GitHub usage only:

    Use this setting to automatically set a reviewer for all new Sourcery pull requests. By default Sourcery will assign the author of the original PR Sourcery reviewed, but options are:

    - `author` - the owner of the original PR or the requester of the original refactoring. The default setting.
    - `none` - no one
    - `owner` - the owner of the base repository. Cannot be used for organizations.
    - `<username>` - a  specific GitHub user
    - `<org/teamname>` - a specific team

    ```
    github:
      request_review: owner
    ```

    You can also specify separate values:

    ```
    github:
      request_review:
        origin: owner
        forked: author
    ```

    **GitHub.Sourcery_Branch**

    This setting is for GitHub usage only:

    Use this setting to name the branches that Sourcery creates with new PRs.

    This must contain {base_branch} which will be replaced with the branch name on the original Pull Request.

    ```
    github:
      sourcery_branch: sourcery/{base_branch}
    ```

- VS Code FAQs
    - How do I know your refactorings won't change my code?

        We run every potential refactoring we make through multiple validation steps to try to ensure that they will never change what your code is doing. If you ever come across a suggestion that would change the function of your code please let us know and we will make a fix ASAP.

    - Is my code secure?

        All of Sourcery's analysis is run fully locally, none of your code is ever sent to our servers or ever leaves your machine.

    - Why does Sourcery sometimes remove comments?

        Some refactorings involve removing lines of code or moving them around, and these lines sometimes have comments associated with them. In these cases we will remove the comments, but we will warn you ahead of time. Look out for the `removes comments` warning next to a refactoring name.

    - Why do I need a token?

        The token helps us check what license you have for Sourcery and makes sure you have access to the right set of features.
