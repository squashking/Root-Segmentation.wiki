# Sprint 4

## Indetified Risk #1
**Risk:** Potential of no access to high GPU units: Should the team not be given access to a computer with higher than 8gb ram, it might not be possible to run the RPT tool.<br/>
**Mitigation Strategy:** We have allocated a group to seek and evaluate additional research papers with different tools that can support lower GPU units. Should the need arise, we can substitute with another paper method.<br/>

## Indetified Risk #2
**Risk:** Change in key staff members on either side of the project. <br/>
**Mitigation Strategy:** Recommend pairing up early for effective hand over. Attempt to complete discrete projects prior to current key staff member leaving, clean handover.<br/>

## Indetified Risk #3
**Risk:** Emerging requirements, increasing scope and moving goal posts may lead to delays and may not be feasible.<br/>
**Mitigation Strategy:** Ensure that communication channels are open, and all team members have a shared understanding of the priorities and objectives. Requirements will be agreed with stakeholders early.<br/>

# Sprint 5

## identified Risk #1
**Risk** Client heavily underestimates the labelling workload.<br/>
**Mitigation Strategy:** We redesigned the labelling workflow by combining SegMATE, Photoshop, and ControlNet preprocessing, etc, which reduced average labelling time per image while maintaining high accuracy.<br/>

# Sprint 6

## identified Risk #1
**Risk** Client doesn't provide data on time.<br/>
**Mitigation Strategy:** Should the client not provide an additional dataset, then we will proceed to train the model with our existing labeled data.

## identified Risk #2
**Risk** RPT model cannot be trained with our dataset<br/>
**Mitigation Strategy:** If this is the case, then we can pivot to using paddleseg because RPT is based on an enhanced version of paddleseg so the results will not be too catastrophically different.

## identified Risk #3
**Risk** Scope creep - Client asks for more deliverables or changes their expectations last minute.<br/>
**Mitigation Strategy:** We are making sure to confirm the client's expectations regularly and also keeping traceability of their acceptance.

## identified Risk #4
**Risk** Training goes well, but testing fails<br/>
**Mitigation Strategy:** This is part of the project. If testing fails, then it is not the desired output but an understandable one that can be reported on.

## identified Risk #5
**Risk** Client Feedback - Client is very slow in providing feedback, this can be a problem because we do not know if the labelling is to the clients satisfaction<br/>
**Mitigation Strategy:** We are to use SegMATE to check on the acceptance of our labelling. If there is a disagreement of the acceptance from segmate and the client then we will show the acceptance from SegMATE.

