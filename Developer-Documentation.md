This document describes how to replicate the development environment for this project.

### SDKs & Tools
* Install .NET SDK version 10 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) or through packages in your linux distro.
* Install Git from the official page [GIT](https://git-scm.com/) or through packages in your linux distro.

### Clone the repository locally
* Run the following command to clone it locally.
  * `git clone https://github.com/johngrotans/CS690-FinalProject-MoodTracker`

### Testing
* CD into the solution folder.
  * `cd MoodTrackerProject`
* Run the test command:
  * `dotnet test` 

If you can see the tests passing, you successfully have the development environment.

### Running
* Go inside the project directory.
  * `cd MoodTrackerProject` CD into solution.
  * `cd MoodTracker` CD into project.
  * `dotnet run`

### Development
The repository is protected so you can not directly commit to the main branch. Please follow the steps to contribute to the project:
* Create a branch.
* Make your changes.
* Test locally and make sure they pass.
* Commit/push your branch.
* Create a pull request.

### Making a release
* Inside the solution directory
  * `dotnet publish`
  * `zip -r MoodTrackerProject.zip *` to create the zip file of the executables.
* Create a new release in GitHub with the appropriate version number and notes.