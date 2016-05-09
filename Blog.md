####April 22nd - April 28th: Week 1
- Read paper on previous work related to regular-expression-like queries: PhyloPattern  
- Joined IRC on Gitter  

####April 29th - May 5th:  
- First meeting with Mentors on Skype  
- Started reviewing ETE code
- quantifiedcode:  
 - "Resolve import naming collision": fixed 3 issues  
 - "Check usage of exploitable MD5 hashes": Ignored. Not used for storing passwords, only for file matching.  
 - "Avoid accessing class members from outside": Skipped. Large task with low priority. All internal. Consider subclassing QDialog.  
 - "Avoid empty exception handlers". Fixed where it says "except Exception:" or simply "except:" to provide the specific range of possible exceptions. If it appears that no exceptions can be raised, then ignored (may want to remove exception handling because since all exceptions are already caught somewhere else). Skipped Exception passing (could provide printing/logging errors as is standard practice but there are reasons not to do it). (Looked through first page of 10 on quanitifedcode list).
 