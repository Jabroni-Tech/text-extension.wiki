Welcome to the text-extension wiki!

How should we structure our JS files?

Options:
1.) Monolithic JS file?
2.) Individual Helper Files?
3.) Hybrid of the two?

The problem with individual helper files is each one needs to be added to the manifest and this would lead to clutter. Monolithic files also would be disorganized and unhelpful. We've decided to pursue the 3rd option. We'll do a mian JS which will be our entry point and will call all the needed utils. All the utils and helper functionality will exist in helper.js.


