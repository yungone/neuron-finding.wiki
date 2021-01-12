
# Ethical considerations

This Wiki sheds light upon the ethical considerations that were made about the impact of this project. Such considerations are becoming increasingly relevant in light of the negative impact that [recent works](http://deon.drivendata.org/examples/) in the field of AI and Machine Learning have had on the society. Project [deon](http://deon.drivendata.org/#checklist-citations) is an effort at moving the conversation forward on such ethical considerations; it provides with a concrete actionable checklist of considerations to be made about a Data Science project. This wiki goes through the checklist, responding to each item.

# Data Science Ethics Checklist

## A. Data Collection
 1. **A.1 Informed consent**: If there are human subjects, have they given informed consent, where subjects affirmatively opt-in and have a clear understanding of the data uses to which they consent?
 - Yes, subjects can be put in an informed position about the data being collected and asked for consent. During one of the team member’s visit to the University Health Centre for acne, a similar situation presented itself. The nurse took pictures of the affected areas primarily for patient records but also presented a form (on iPad) asking for permission to use the images for research and instructional purposes by the school. The form clearly showed the data (the pictures) being shared and summarized the intended usage. Drawing inspiration from the visit, while seeking permission to collect and use the data, we could present what a time series calcium fluorescent data looks like and explain that we’re collecting it for developing drugs to treat neurological disorders, going into more detail if the subject wants to. Also, of course, detailed information about the study would also be put on a well-made consent form like [this](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=2ahUKEwjbpsyZq6jhAhVOS60KHbiiCb0QFjAAegQIAxAC&url=https%3A%2F%2Fresearch.uga.edu%2Fdocs%2Fforms%2Fcompliance%2Fhso%2Fconsent-form.doc&usg=AOvVaw0IiGJQ8aQnfjXFjqG2K3ID).


 2. **A.2 Collection bias**: Have we considered sources of bias that could be introduced during data collection and survey design and taken steps to mitigate those?
 - Subjects for the study can be recruited by making a call for participation to the whole university community although such a method would induce self selection bias: What kind of people are more likely to respond to a call for participation? The University demographic is not be representative of general population to begin with. Students - typically young, healthy people in late teens or early twenties - make up a large proportion of the university community and even if everyone was equally likely to respond to the call, the dataset would still be skewed.


 3. **A.3 Limit PII exposure**: Have we considered ways to minimize exposure of personally identifiable information (PII) for example through anonymization or not collecting information that isn't relevant for analysis?
 - Science is a skeptical interrogation of the universe; Scientific claims must be backed by experiments and the experiments must be reproducible. Sharing the data along with results is essential but it need not include any PII. While attributes like race, age, family disease history etc. may be part of the analysis, and hence require sharing, we don’t imagine any PII being part of the analysis. Furthermore, we don’t even imagine recording anything beyond UGa-Ids and email addresses of the subjects to begin with and these could be easily hidden in the database by generating random proxy keys and linking them with the real primary key (say UGa-Id) through a separate database table. This would probably secure things by design: the new database will have proxy keys on the tables containing the relevant subject information and could be more freely shared.


## B. Data Storage
 1. **B.1 Data security**: Do we have a plan to protect and secure data (e.g., encryption at rest and in transit, access controls on internal users and third parties, access logs, and up-to-date software)?
 - Extending on the previous point, the PII could be easily segmented out into a different database table that could be locked to desired level of security. By having proxy keys in the data tables relevant to the study, members of the research lab at various levels could access the desired information but not any PII. If the data is being stored on cloud cloud service like AWS, we'd imagine that setting up access control and logs would not be too hard.

 2. **B.2 Right to be forgotten**: Do we have a mechanism through which an individual can request their personal information be removed?
 - If someone requests for their shared information to be removed from the study, it can be done but only to an extent. If the study is still ongoing, the subject’s data can be removed, models rebuilt and the analysis redone to reflect the change in data (this could be a periodic process for efficiency). But once the results have been published, subject’s anonymized data would be out in the open and a complete removal without a trace might be an impossible proposition. 


 3. **B.3 Data retention plan**: Is there a schedule or plan to delete the data after it is no longer needed?
 - If a publication is made, then anonymized data would be pushed out to the public and a total removal would again be an impossible proposition. Moreover, for reasons talked about in A.3, a point in time at which the data would no longer be needed will probably not be the case here.


## C. Analysis
 1. **C.1 Missing perspectives**: Have we sought to address blindspots in the analysis through engagement with relevant stakeholders (e.g., checking assumptions and discussing implications with affected communities and subject matter experts)?
 - Apple’s HealthKit didn’t have the ability to track menstruation and leading facial recognition software did significantly worse at recognizing people with darker skin tones. Former appears to be a clear case of a missing perspective and latter, perhaps one of sampling bias induced my missing perspectives. As for our study, we’d have to know more about it - it’s goals, methods and applications - in order to try to answer this question.

 2. **C.2 Dataset bias**: Have we examined the data for possible sources of bias and taken steps to mitigate or address these biases (e.g., stereotype perpetuation, confirmation bias, imbalanced classes, or omitted confounding variables)?
 - Our dataset would be biased, as discussed in A.2 but as for addressing this bias, it seems like that we would once again have to know more about the study to try to understand the impact this bias will have before we can attempt to address it.


 3. **C.3 Honest representation**: Are our visualizations, summary statistics, and reports designed to honestly represent the underlying data?
- Yes, we’ve done genuine science. There was no intentional manipulation of anything to skew the model. 


 4. **C.4 Privacy in analysis**: Have we ensured that data with PII are not used or displayed unless necessary for the analysis?
- As discussed in A.3 and B.1, PII would not even be accessible / need to be accessed while conducting the analysis. PII would not be part of the analysis, nor would it be part of the published results.


 5. **C.5 Auditability**: Is the process of generating the analysis well documented and reproducible if we discover issues in the future?
- The process of generating the analysis is clearly documented as the best as we could. And it is reproducible by following the document in README page.

## D. Modeling
 1. **D.1 Proxy discrimination**: Have we ensured that the model does not rely on variables or proxies for variables that are unfairly discriminatory?
 - The dataset is just grayscale time-series images being analyzed for neuron activation. We don’t imagine there to be any proxy variables here. 

 2. **D.2 Fairness across groups**: Have we tested model results for fairness with respect to different affected groups (e.g., tested for disparate error rates)?
 - To do so, we would have to segment the set of possible subjects into groups. This might involve consulting an expert or a simpler approach might be to just look at the features we’ve recorded and exhaustively segment against those (much like unit tests are designed) and then compute disparate error rates for each group.

 3. **D.3 Metric selection**: Have we considered the effects of optimizing for our defined metrics and considered additional metrics?
 - Instead of using a simple classification accuracy, this work is tested by the combined score of the precision, recall, inclusion, and exclusion

 4. **D.4 Explainability**: Can we explain in understandable terms a decision the model made in cases where a justification is needed?
 - As for the NMF, it reduces the dimensionality of a matrix by factorizing it into two matrices W and H. It can be interpreted as clustering, and it can be taken as a feature extractor.

 5. **D.5 Communicate bias**: Have we communicated the shortcomings, limitations, and biases of the model to relevant stakeholders in ways that can be generally understood?
 - N/A

## E. Deployment
 1. **E.1 Redress**: Have we discussed with our organization a plan for response if users are harmed by the results (e.g., how does the data science team evaluate these cases and update analysis and models to prevent future harm)?
 - This begs the question - how will the study results or the models be used? If it's a scientific publication and we've made a mistake in our analysis or interpretations, we can acknowledge, apologize if necessary and rectify the mistake.

 2. **E.2 Roll back**: Is there a way to turn off or roll back the model in production if necessary?
 - This begs the question - how will the model be deployed?

 3. **E.3 Concept drift**: Do we test and monitor for concept drift to ensure the model remains fair over time?
 - Our modeling was once and done and since the model doesn’t evolve overtime, we don’t imagine there to de any drifting but the model may be biased to begin with.


 4. **E.4 Unintended use**: Have we taken steps to identify and prevent unintended uses and abuse of the model and do we have a plan to monitor these once the model is deployed?
 - This begs the question - where can the model find application?


Data Science Ethics Checklist from project [deon](http://deon.drivendata.org).
