Got this setup now, run: 

npm test

npm test -- -g "List OneTimeEvent"

Can I start tests inside Atom? 
******************************************

https://serverless.com/framework/docs/providers/aws/guide/testing/

https://medium.com/vandium-software/unit-testing-aws-lambda-functions-in-node-js-7ad6c8f5000

https://serverless.com/blog/tdd-serverless/

https://github.com/SC5/serverless-mocha-plugin 
https://github.com/SC5/lambda-wrapper

Need to be able to parse paremters to the function call: https://github.com/SC5/serverless-blog-workshop/blob/master/test/posts.js 


https://www.google.dk/search?dcr=0&ei=eWn_WfjxNoP1kwXLz6foAw&q=test+aws+lambda+locally&oq=test+aws+&gs_l=psy-ab.3.0.0i203k1l10.239403.240745.0.242854.9.9.0.0.0.0.109.862.6j3.9.0....0...1.1.64.psy-ab..0.9.861...0j0i131k1j0i67k1j35i39k1.0.vYhKyXrDrDM 

https://hackernoon.com/running-and-debugging-aws-lambda-functions-locally-with-the-serverless-framework-and-vs-code-a254e2011010 (Maybe just use invoke?!)

This could be a good guide for later: https://medium.com/a-man-with-no-server/unit-testing-a-serverless-application-b0e877142be5 (Some good structure and pure local) 

Also look into moving the default potition of sls test

Maybe read later: https://claudiajs.com/tutorials/designing-testable-lambdas.html

Need to read this: https://aws.amazon.com/about-aws/whats-new/2017/08/introducing-aws-sam-local-a-cli-tool-to-test-aws-lambda-functions-locally/ (completely idfferent way of doing it, would maybe work if I started over) :( 

This is overkill: https://medium.freecodecamp.org/how-you-can-speed-up-serverless-development-by-simulating-aws-lambda-locally-41c61a60fbae 