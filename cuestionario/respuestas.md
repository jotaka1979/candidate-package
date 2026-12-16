# Answers

Write each answer under the block with the same id. Decision first, then reasoning. Do not copy the scenario back; use its figures and constraints.

---

## Q01
*About 200 words.*

If the issue appeared suddenly without any change in the application, my first approach will be to evaluate the execution plan for the query produced by the application, it will help pointing what is the most consuming activity for the query, and can suggest a possible missing index in the related tables, even this excercise can be done comparing the two clien scenarios, the slow and the fast one to have a more specific diagnosis. Another activity to do is to analyze the existance of the pagination, if the application is bringing all the information stored in the database without this pattern, the resources memory and traffic are overconsumed to show only a few of them, the lack of this pagination feature migth be a good explation of how the small client has a better response time than the bigger ones. This approach can save resources only transfering the data that needs to be shown in the page per time, with the chance to jump into the others with a navigation bat.

---

## Q02
*Write the message itself, 120-200 words.*

Hi Operator Director

Today since 14:10 our document upload service started to fail for the 35% of the uploads, this service is used for about 900 field employes and their uploaded documents are important for the payroll run which is done every Friday at 17:00. As part of our initial investigation, we guess that the issue is being caused by a storage quota in the servers used by the document upload service. As part of the possible and inmmediate solution, We can modify the configuration of the servers, and the results migth be reflected in about one hour, this will help us to determine if the configuration is the root cause for the issue. If the configuration change don't resolve the problem, we can scalate the problem to the infraestructure team, and their response normally takes one business day. We will inform the actions and the results in about two hours.


---

## Q03
*About 250 words.*

The structure for the API can use a facade pattern where the 15 APIs are exposed as a single service encapsulating all the authentication, authorization, rate limiting, request validation and monitoring features in one single side, behind the main API, the logic can be splitted in different microservices offering to the team the ability to have a their own CI/CD strategy, F.I pricing rules and document generation can be delivered in a weekly basis meanwhile other services can continue with their montly basis changes. I discard handling everything as a single project because some features migth block releasing others, this will change if the changes cadence is the same for all of the services.

---

## Q04
*About 200-250 words.*

The solution is not appliying a clean code strategy b/c all the logic is embebed in one single method stablishing more than one responsability, all the code needs to be refactored using the clean code practices which basically one method is responsible for only one activity spliting the current logic into multiple calls , F.I, instead of having only OrderService, another methods as InputValidation, DiscountCalculation, ServiceInvocation, OrderSaving, and EmailNotification can be created, with their own specific unit testing covering the scenarios for their particular responsibilities. The same strategy can be applied to OrderPageComponent, also removing the discount rules logic b/c having it in both can cause issues if they're not in sync. DiscountCalculation and EmailNotification can be extracted to a different service if they are reusable or the cadence of the changes start to be different from the Order behavior.

---

## Q05
*About 250 words.*

For this scenario is better to commit only the work that is doable for the sprint which means that the original scope needs to be decompose and estimated as a separated things, the core logic migth include the flow to load the document from the user device to the final repository including the size limits verification, malware scaning can be handled as a separe task, the same applies to the approval workflow and compensation for the failure scenarios, the new structure now can be estimated and negotiated with the PO to check what scope can be released into the next sprint if is possible. Nothing needs to be discarded b/c is part of the original requirement and the first slide obviosly needs to contain the core workflow b/c is the MVP for the requirement. 
---

## Q06
*About 200-250 words.*

(your answer)

---

## Q07
*Write the message itself, 120-200 words.*

(your answer)

---

## Q08
*About 200-250 words.*

(your answer)

---

## Q09
*About 250-300 words.*

(your answer)

---

## Q10
*About 200-250 words.*

(your answer)

---

## Q11
*About 250-300 words.*

(your answer)

---

## Q12
*About 250 words.*

(your answer)

---

## Q13
*Write the note itself, 120-200 words.*

(your answer)

---

## Q14
*About 200 words.*

(your answer)

---

## Q15
*About 250 words.*

(your answer)

---

## Q16
*Write the message itself, 120-200 words.*

(your answer)
