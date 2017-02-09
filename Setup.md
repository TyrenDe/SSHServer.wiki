If you are following along with .NET Core, you can create an empty folder do this work.  If you are using another technology, you should use this section to create an empty console application and get ready to write code.

Go to am empty folder:
`mkdir src\SSHServer`
`cd src\SSHServer`
`dotnet new`
`cd ..\..`
`mkdir test\SSHServerTests`
`cd test\SSHServerTests`
`dotnet new -t xunittest`
`cd ..\..`

`Create global.json with:`
	`{`
	  `"projects": [ "src", "test" ]`
	`}`

`dotnet restore`
`dotnet build src\SSHServer`
`dotnet build test\SSHServerTests`
`dotnet test test\SSHServerTests`

`Create VS solution`
`- Open src\SSHServer\project.json`
`- Save As and go up to the root directory and save`
`- Add Existing project and choose test\SSHServer\project.json`
`- Add Existing Items for: .gitignore, global.json, LICENSE, README.md (as appropriate)`
`- Create solution folder for: 'src' and 'test' and move projects into the correct folders`

`Note: you may need to update the test\SSHServerTests\project.json to:`
	`"dotnet-test-xunit": "2.2.0-preview2-build1029"`