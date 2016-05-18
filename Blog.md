####April 22nd - May 5th: Weeks 1 & 2
- Read paper on previous work related to regular-expression-like queries: PhyloPattern  
- Joined IRC on Gitter    
- First meeting with Mentors on Skype  
- Started reviewing ETE code
- quantifiedcode:  
 - "Resolve import naming collision": fixed 3 issues  
 - "Check usage of exploitable MD5 hashes": Ignored. Not used for storing passwords, only for file matching.  
 - "Avoid accessing class members from outside": Skipped. Large task with low priority. All internal. Consider subclassing QDialog.  
 - "Avoid empty exception handlers". Fixed where it says "except Exception:" or simply "except:" to provide the specific range of possible exceptions. If it appears that no exceptions can be raised, then ignored (may want to remove exception handling because since all exceptions are already caught somewhere else). Skipped Exception passing (could provide printing/logging errors as is standard practice but there are reasons not to do it). (Looked through first page of 10 on quanitifedcode list).

####May 6th - May 19th: Weeks 3 & 4
 - Read two papers regarding another tree pattern search tool: Tree pattern matching suite, TPMS.
 - Their 2005 paper discusses basic algorithm (minus one key detail) 
 - Their 2009 paper discusses an improvement (query trees can now be collected by users, not just from within their own database) and gives examples. 
 - This tool and the PhyloPattern tool both know about each other but compare their software to one another. PhloPattern simply says that TPMS is restricted to their own database (which is was at the time) and TPMS simply says that PhyloPattern 
- Searched [forums](http://stackoverflow.com/questions/17129785/how-to-match-a-tree-against-a-large-set-of-patterns "Stack Overflow") and [conference proceedings](http://wwwmayr.in.tum.de/konferenzen/Jass03/presentations/schwartz.pdf "Tree Pattern Matching") for relevant topics.
- learned details of the languages of the two programs [PhyloPattern](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-10-298 "Table 1") and [TPMS](https://github.com/tbigot/tpms/wiki/tpms_query "TPMS Query") to look for a commonality in techniques for structuring queries.
 - The language should provide an abstraction of the work that needs to be done toward query evaluation, and provide clues for doing this work while making as few passes over the input data as possible. 
  - It should not be assumed that the user knows python or newick syntax and that the user is not necessarily a biologist or a programmer (could be a little of both). 


