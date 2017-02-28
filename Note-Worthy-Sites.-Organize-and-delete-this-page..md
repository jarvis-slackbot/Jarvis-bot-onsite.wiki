#Node

To cover asynch concept and get use to callback format: https://nodeschool.io/  
`npm install -g learnyounode`

##npm

Practice npm: https://nodeschool.io/  
`npm install -g how-to-npm`

* npm doc: https://docs.npmjs.com/cli

* nodejs npm: https://www.tutorialspoint.com/nodejs/nodejs_npm.htm

* node quick guide: https://www.tutorialspoint.com/nodejs/nodejs_quick_guide.htm

##express

Practice and explore express.js framework: https://nodeschool.io/  
`npm install -g expressworks`

* https://www.tutorialspoint.com/expressjs/index.htm

* https://www.tutorialspoint.com/expressjs/expressjs_hello_world.htm

* https://www.tutorialspoint.com/expressjs/expressjs_best_practices.htm

* https://www.tutorialspoint.com/nodejs/nodejs_express_framework.htm

##bash

Practice bash: https://nodeschool.io/  
`npm install -g learnyoubash`

31-34, 45-, 49 node essential, then express https://www.youtube.com/watch?v=h3o8PdCW0-A&list=PLVjmhljdg0BEj7EpSXaxYJiCWwHwXhuV1&index=30



#Claudia

0.Claudia.js.url https://claudiajs.com/

1.Tutorials and guides.url https://claudiajs.com/tutorials/index.html

2.Documentation.url https://claudiajs.com/documentation.html

3.claudiajs-example-projects- Simple example projects that show how to use ClaudiaJs.url https://github.com/claudiajs/example-projects

a0. Deploy to AWS Lambda hassle-free.url https://claudiajs.com/claudia.html

b0.Claudia API Builder.url https://claudiajs.com/claudia-api-builder.html

b1.claudia-api-builder-api.md at master '$'\302\267'' claudiajs-claudia-api-builder.url https://github.com/claudiajs/claudia-api-builder/blob/master/docs/api.md

c0. Claudia Bot Builder.url https://claudiajs.com/claudia-bot-builder.html

c1.claudia-bot-builder-API.md at master '$'\302\267'' claudiajs-claudia-bot-builder.url https://github.com/claudiajs/claudia-bot-builder/blob/master/docs/API.md

c2.claudia-bot-builder-SLACK_MESSAGE_MESSAGE_BUILDER.md at master '$'\302\267'' claudiajs-claudia-bot-builder.url https://github.com/claudiajs/claudia-bot-builder/blob/master/docs/SLACK_MESSAGE_MESSAGE_BUILDER.md

c3.claudia-bot-builder-SLACK_DELAYED_REPLY_BUILDER.md at master '$'\302\267'' claudiajs-claudia-bot-builder.url https://github.com/claudiajs/claudia-bot-builder/blob/master/docs/SLACK_DELAYED_REPLY_BUILDER.md


#AWS

0b. Writing JavaScript Applications with the AWS SDK (TLS303) - AWS re-Invent 2013 - YouTube.url https://www.youtube.com/watch?v=fpaEA6FM8K0&t=140s

##Go to link; contains javascript SDK info
sdk0. SDK Main Page http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/

sdk1. EC2 http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/EC2.html

sdk2. S3 http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/S3.html

sdk3. RDS http://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/RDS.html

##documentation (not sdk info)
d0.AWS Documentation.url https://aws.amazon.com/documentation/

d1.AWS SDK for JavaScript Documentation.url https://aws.amazon.com/documentation/sdk-for-javascript/

d2. Amazon API Gateway Documentation.url https://aws.amazon.com/documentation/apigateway/

d3.AWS Lambda Documentation.url https://aws.amazon.com/documentation/lambda/?icmpid=docs_menu

d4.Amazon Elastic Compute Cloud (EC2) Documentation.url https://aws.amazon.com/documentation/ec2/?icmpid=docs_menu

d5.Amazon Relational Database Service (RDS) Documentation.url https://aws.amazon.com/documentation/rds/?icmpid=docs_menu

d6.Amazon Simple Storage Service (S3) Documentation.url https://aws.amazon.com/documentation/s3/?icmpid=docs_menu


##topic or devTools

0.-tools-Tools (dev,sdk, ide, cli) for AWS.url https://aws.amazon.com/tools/

t0.-javascript-JavaScript Developer Center.url https://aws.amazon.com/javascript/

t1.-sdk for node js-AWS SDK for JavaScript in Node.js.url https://aws.amazon.com/sdk-for-node-js/

t2.-sdk for browser-AWS SDK for JavaScript in the Browser.url https://aws.amazon.com/sdk-for-browser/


#Slack--empty




#JavaScript 

 ##Design Patterns

  * 4 JavaScript Design Patterns You Should Know https://scotch.io/bar-talk/4-javascript-design-patterns-you-should-know

  * JavaScript Design Patterns http://www.dofactory.com/javascript/design-patterns

Eloquentjavascript http://eloquentjavascript.net/


#Tools

Brackets has jLint built-in

documentation.js http://documentation.js.org/

jsdoc https://github.com/jsdoc3/jsdoc


#Notes

##From how-to-npm

0.

	install npm

	npm install npm -g //for latest

1.

	npm init //creates package.json

2.

	npm adduser

	npm login

	npm whoami //good to know who your'e signed as

3.
	
	//I saw this important only for categorizing, but
	//Found it is VERY important to apply a scope if the package name is already owned in the global scale of npm
	npm init --scope=<whatever>

	git init //Start git repo. Was a bonus, just a reminder too


4.

	npm install [@scope/module@version]

5.

	npm ls //see all node_modules and dependencies

6.

	//npm run script //to run scripts
	//edit package.json "scripts":{"script1": "bash script here"}
	npm script //edit package.json "scripts":{"script1": "bash script here"}

7.

	nano README.md

	npm init //place git url here, i think you don't use .git for repo

8.

	//npm owner wasn't covered, but VERY important. this is to avoid used package names in npm. 
	//use npm owner ls, to view owners and npm scope to apply a different scope for project name uniqueness
	npm owner ls [<@scope>/]<pkg>
		add, rm, ls
	//add the --access, cause default is private and you must have paid npm to post this way for private repos. 
	//The other repo scope is protected.
	npm publish --access public 
	



9.

	npm version

	npm view <pkg> version 

	//npm version (0.0.0) [<newversion> | major | minor | patch | premajor | preminor | prepatch | prerelease | from-git]

	//       1.2.3

	//       ^ ^ ^

	//       | | `-- Patch version. Update for every change.

	//       | `---- Minor version. Update for API additions.

	//       `------ Major version. Update for breaking API changes.

10.

	npm publish

11.

	//from ex 11&12

	//npm dist-tag

	npm dist-tag add @<scope>/<pkg>@<version> [<tag>]

	npm dist-tag rm @scope/<pkg>@version <tag>

	npm dist-tag ls [@scope/<pkg>@version]

		ex: npm dist-tag add @scope/pkg@1.0.1 verify

	npm help dist-tag // for more info

13.

	//not sure, but I think this outdated method is based/dependent on package.json version range

	npm outdated //detects compatible releases

14.

	npm update //updates all deps to max package.json allows

15.

	//aka npm uninstall

	npm rm <pkg> -S /use to remove and remove from package.json







