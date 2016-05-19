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

YAML

   If using Pyyaml, this is relevant: http://pyyaml.org/wiki/PyYAMLDocumentation#YAMLsyntax  
   Here's two examples of how you might define constraints on a tree using YAML.    YAML normally consists of key : value pairs separated by a colon.  You can have more complex nested structures where each level has a name, followed by a colon, and an indented list of sub-attributes, which might themselves have nested structure.  Dashes before elements indicate they're an (ordered) list. Here's an example of how a general phylo tree might look.  Note that dist is an attribute on the node above it.  Don't pay attention to the bullets, it is the indents that are important.

- Mammals:  
 - Apes:  
     - dist: 0.5   
     - Human:  
       - dist: 0.1  
     - Chimp:  
       - dist: 0.1 
 - Raccoon:  
   - dist: 0.6  


   Normally each element needs a name (left side of the colon).  We can get around that by using nested lists. Lists are just ordered lists of values (without names).  

- (length(@.name) < 3 or @.name == "pasa") and @.dist >= 0.5
    - len(@.children) > 2
    - @.name in ("hello", "bye") # may need quoting since comma is special char

   Another way to represent the above set of constraints, where we use the key: value syntax to define constraints (the values) on individual node attributes (the keys). I'm using 'this' as a shorthand for the given attribute you should be able to convince yourself that this syntax (compared to the  above) does not allow you to constrain one attribute OR another (only AND) i.e. if we replace 'and' with 'or' in the first constraint above: (length(@.name) < 3 or @.name == "pasa") or @.dist >= 0.5 there's no way to represent that in the syntax below. these constraints are on the root node.

- name: length(this) < 3 or this == "pasa"
 - dist: this >= 0.5
 - child1:
    - children: len(this) > 2
 - child2:
    - name: this in ("hello", "bye")



