Refer to FHIR PA Work Group Review of FHIR EMPI
https://confluence.hl7.org/display/PA/2019-07-03+Conference+Call

**1.**"The $match operation would not physically "link" the patient resources, it would return them in the same bundle. A system may choose to use these results to perform a subsequent link if desired, however, isn't a byproduct of the query."

$match operation is to execute general EMPI match operation, it links the given patient resource with similar enough patient resources according to the underlying EMPI Provider's match strategy.

**2.**"Need to contrast the $match and $search, Does the search return candidates for merge/link, or the behavior once that activity is complete (probably the latter) - there is no real information included as to the impact of merged/linked patient resources"  

$search is to perform a probabilistic/fuzzy search and return a list of matched resources according to the underlying EMPI Provider's search strategy by differentiating with SQL database search, it does not relate or impact to the merge/link operation. $search does not link any resources while $match does. 

**3.**"Is the $potential intended just to provide a set of potential duplicates, and not around a specific patient, and not likely done while searching for a Patient (which would be via $match or $search)"

A general EMPI provider will generate a list of potential duplicates in the EMPI database during the matching process requiring a manual decision of each potential duplicate. A general EMPI provider usually provides a tool to resolve potential duplicates. $potentail operation is to retrieve if the system contains any potential duplicates.

**4.**"Merge operation says it does 2 types of unmerging, need to provide additional examples to ease understanding this operation, as wasn't sure if this was describing the system A merging 2 patient resources, and then the impact on system B and the EMPI also."

There are two different levels of merge operation in an EMPI system, merge two source resources or merge two golden resources: <br>
   **1)** Two source resources from the same source domain are identified the same, merging takes one source resource to merge to a target resource, ends with one survived resource, and the merged resource is not visible.   
   **2)** Two golden resources from the EMPI domain are identified the same, merging takes one source golden resource to target golden resource, ends with one survived golden resource and the merged resource is not visible. The underlying EMPI provider manages how to merge two golden records. 
  
**5.**"Unlink, a good start, but much more detail to go in"

Will build detailed scenarios and messages

**6.**"Link/unlink is more simple as noted, but the impact on searching needs to be noted, specifically that the FHIR client needs to do more work when seeking referenced content"
     
Will build detailed scenarios and messages

**7.**"Question on compartments too - client assumes the responsibility for processing - those on the call think that compartment should NOT span all linked content, sometimes doing it, and other times not would be unpredictable (including over federated servers)"

Need more clarification on it

**8.**"Is this paper intended to really be covering the EMPI usage - and at present covering the impacts of merge/link"

Yes, it is intended for the EMPI usage. 

    