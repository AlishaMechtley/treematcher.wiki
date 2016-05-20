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
 - Their 2005 paper discusses basic algorithm (minus one key detail). Their 2009 paper discusses an improvement (query trees can now be collected by users, not just from within their own database) and gives examples. 
 - This tool and the PhyloPattern tool both know about each other but compare their software to one another. PhloPattern simply says that TPMS is restricted to their own database (which is was at the time) and TPMS simply says that PhyloPattern 
- Searched [forums](http://stackoverflow.com/questions/17129785/how-to-match-a-tree-against-a-large-set-of-patterns "Stack Overflow") and [conference proceedings](http://wwwmayr.in.tum.de/konferenzen/Jass03/presentations/schwartz.pdf "Tree Pattern Matching") for relevant topics.
- learned details of the languages of the two programs [PhyloPattern](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-10-298 "Table 1") and [TPMS](https://github.com/tbigot/tpms/wiki/tpms_query "TPMS Query") to look for a commonality in techniques for structuring queries.

###Regular-expression-like Syntax

   I focused on the regular-expression-like syntax used in each program, learning the details of how to write queries for TPMS vs PhyloPattern, making comparisons and focusing on the advantages of each language.  

   *Example: search for a subtree with three nodes A, B, C and where B and C are siblings and A is attached to the parent node.*  

   PhyloPattern Query:  
   
   Tags (which may be empty brackets) are required for every group of nodes. As a result, the syntax contains several layers of brackets making it difficult to read. There are also several grammar rules to learn (at least 14 grammars and 4 symbols).   
   ``` @[[Species(‘ A)’,[[Species(‘B’),Species(‘C’)],[]]],[]] ```
   
   TPMS query: 

   Uses a (Parameters/Subtree Constraints/Leaf Constraints) format. It is easy to read but is very literal (lacks ways of collapsing nodes; it is not possible to specify fuzzy patterns in which some species are optional for the search.). Finding families containing a large number of species and exactly matching this pattern is difficult in TPMS.  
   ``` (//A,(!//B,!//C)) ```

#Notes:
   Newick trees can not be used directly in queries.  In neither case can you give a list of newick trees directly as a queries (though, to be fair, it would be much easier to manipulate newick trees to become TPMS queries than PhyloPattern, so such searches are still feasible in at least one of the programs). The current prototype implementation of treematcher uses a python-like syntax based on newick structure, which allows for trees to be searched directly. Suggested syntax for the same query above using ETE treematcher:  (A,(B,C))
PhyloPattern is built on the prolog language which enables many options for creating complex queries whereas TPMS is built from the need to perform specific types of queries on gene sets. TPMS is easy to read but is limited in the types of questions you can ask. In our program, the syntax is based both on enabling easy querying of common biological questions(through predefined and user-built functions) AND a python-based syntax that allows for complex queries. THis will allow the program to be both flexible and easy-to-read. 

   Examples of questions we would like to ask and possible functions to build: 
   - Is there evidence of domain shuffling? 
   - Have there been gene loss events?
   - find sets of orthologs in a specific taxon using a pattern corresponding to the subtree of a species tree containing   the given taxon. If a gene tree contains exactly this pattern, then the most parsimonious hypothesis is that the matching sequences are orthologous. (according to TPMS paper). 
   - The issue of whether all animals with a specific characteristic form a single clade. Example: all animals that moult an exoskeleton (such as the coelomate arthropods and the pseudocoelomate nematodes) form a distinct clade.

My goal this week is to come to begin forming ways to ask those queries using either the python-like syntax or predefined python functions.
