## Proposed
- [ ] date, time
- [ ] file name, file name with extension
- [ ] set active class on current page
- [ ] path to file from project root
- [ ] paths (relative) to other referenced files (useful if you have a static site and organize your pages into folders. So in the navbar on the index.html page for example, you would just add something like "{{assemble.path.relative}}/contact-us.html" to the href for the link to the contact page, and then the helper would would insert the correct path to that page, so you wouldn't even really need to think about where the other files are located, as long as the file names are unique - or, if you had two files with the same name you could do something like this: "{{assemble.path.relative}}/domains/search.html", and "{{assemble.path.relative}}/themes/search.html", so the helper would use the folder and the file name to reconstruct the path. In other words, in cases where you will have duplicate file names, you can add as many folders before the file name as you need for the file name to be recognized as unique. Make sense? 
 
## Implemented