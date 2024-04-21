# A. Company Name
## Tone Tech Labs
![ToneTechLabs](https://github.com/NFerreira98/CS230-FinalProject/assets/142639216/a0f67bbe-3784-43ee-ba3d-fb94b8a20a8f)

# B. Long-Term Vision Statement

At Tone Tech Labs, our vision is to revolutionize the health and fitness industry with cutting-edge technology that allows users to live healthier lives. 

## 1. Goals:
One of our main goals is to allow an easy entryway for beginners to start their fitness journeys. In a world where everything everyone does is accessible online, sometimes people just want to maintain their privacy when exercising. Our product allows users to enhance their fitness levels without needing other people to support them. At our company, we want to ensure that everything the user needs to progress is contained within the product itself so that no 3rd party is needed in the process. We will do this through our personal trainer app that records the user's workout form and gives them feedback on how to improve it.

Another goal we have is to create a personalized environment that our users will thrive in. As mentioned in goal one, we want our product to allow the user to exercise without the needs others and a big reason for this is because many people don’t like the pressure that comes with having someone else criticize them. For example, if someone has social anxiety, having a personal trainer would be a problem for them as they might feel judgment coming from them. On the other hand, some people love the pressure and feel that they are more productive in that kind of atmosphere. With our product, we want to find the unique conditions that make each person as successful as possible.

## 2. Idea Origination:
We’ve noticed that many people start exercising without background knowledge but all exercises should follow proper form otherwise they are risking a potential injury. One of our group members is a personal trainer so the idea stemmed from wanting to provide people with an app that allows them to check their form through motion detection. The idea is feasible enough that every gym can implement this program into their app and it would save many people from injuries. 

## 3. Purpose/Values/Mission:
Our purpose is to minimize the amount of injuries from exercising. This can also dwell into other things like sports and it can be a viable tool for athletes. We realize that progression in weightlifting and sports requires long hours of work and dedication. The worst thing that can happen is for your progress to be backtracked all due to an improper execution of an exercise. We value time and continual improvement and this program will ensure that. Our mission is to be big enough so that gyms and coaches can use this program to promote a safer protocol for weight training.

## 4. Key Questions
Because of our purpose and goal in mind, we want our users to find our product more convenient to use if they do not want to get coached by a human personal trainer. With that said, we want the users to be able to figure out the correct postures and weights they need for their physical health to progress on their own. Our first question would be, what strategies can we use to improve the AI’s ability to correct a user’s weightlifting form?  Our second question would be, how can the user personalize the personal trainer experience so that it is knowledgeable on the user’s preferences and fitness goals? Our third question would be, what are the limitations and the benefits of having an AI personal trainer compared to a human personal trainer? 

# C. Strategy with Ethical Impacts AND Ethical Safeguards:

## 1. OKRs

### a. Achieve an accuracy rate of 85% for the machine learning model
One OKR for our product is that we want to have an accuracy rate of 85% for our machine learning model. Our form detection app needs to be able to gauge the user’s current form accurately to determine how they can improve it to as close to perfect as possible. Within 3-5 years our model should be refined enough to reach this OKR to provide the user with an optimal experience.

### b. Achieve a 90% success rate in user form improvement in 1 month
Another OKR for our product is having a 90% success rate in user form being improved over a month. This is an important milestone for our product as the entire premise is to help the users learn how to work out the correct way. 

### c. Incorporate our program in 10,000 gyms within 5 years
One more OKR we have is to implement our personal trainer tool in 10,000 various gyms apps within the next 5 years. 

## 2. Metrics

### a. Measuring the accuracy with a validation data set
For our first OKR, a measurement of success is measuring the accuracy and precision of the model. In machine learning, accuracy refers to the model's ability to determine overall correctness(predicting a person's form). We would need to initially gather some data on workout form that we know the true value of(what the user’s actual form is) and see how close our model gets to that value. To get this initial data, we need to have people manually annotate the correct form(since our product is targeted at beginners who want to exercise solo, we don’t want self-feedback or have them ask others to critique their form) or use an existing set of data that is already labeled.

### b. Measure the user's form over different time intervals
For our second OKR, we will measure success by determining how close the user’s form is to the baseline/optimal form at different time intervals. For example, if a certain exercise requires the user to bend their arms at a 45-degree angle, we will check how much closer they get to that position over several different workout sessions. After 3-5 years we want 90% of our users to be closer to the correct form from where they started. Ideally, this success rate would be higher but there may be people who aren’t in good enough shape to make progress within a month. 

### c. Measure how many people are actively using the app on a per-gym basis
For our third OKR, we will measure our success by the amount of people in the gym being an active user of the program. For example, if we’re looking at a specific gym like City Sports, the gym may have an average of 3500 members going in and out of the gym daily. If ⅓ of those members are using the program then this meets our goal. Now the ratio of this scales with the amount of members through the gym. We can also measure the metrics through the sports teams in schools. For example, a football team in high school may have 50 people, if ⅓ of those players are using the program to correct their form, then it’s a success.

## 3. Ethical Impact(s)/Issue(s)

### a. Having biased data
An ethical issue related to this OKR is that an inaccurate model might be trained because of the kinds of people willing to share their workout forms with us. For example, we could be more likely to get data from people who already have experience in weight training and are only looking to touch up their form so the model may be skewed more towards them. Additionally, people with poor form might be afraid of being judged so they might try to push themselves too hard when being analyzed which can make it more difficult to accurately assess them. 

### b. Poor feedback
An ethical issue related to our second OKR is that our form detection app can potentially give the user poor or blatantly wrong feedback. This is an ethical concern because our users could be encouraged to develop incorrect forms which can then lead to other poor workout habits. If they do this, the user may even end up injuring themselves due to an incorrect algorithm which would be the fault of our company.

### c. Recording bystanders and data breaches
An ethical issue related to our third OKR is that other people around the user might not be comfortable being in the camera’s view. When our app evaluates the user’s form, there will potentially be people in the background of the image/video. This would require the user to get the consent of those around them. Also, if we train using this data, it will have to be stored somewhere online. This can be a major ethical concern as a data breach could have the user’s data compromised but also unwilling participants in the evaluation process.

## 4. Ethical Safeguards

### a. Caution the user and add human oversight
An ethical safeguard to the first OKR would be to let the user know that the process of improving their form is our number one goal and that they should not be afraid of sharing their exercise form with us since we only want to help them improve. Another solution we can have is to target the app towards gyms that are more beginner-friendly so that we can get more diverse data than just people who already know what they're doing. One more solution is that we can make sure each person's data is anonymous to make them feel more comfortable knowing that they aren't be scrutinized.

### b. Use diverse training sets and give users proper educational material
A safeguard for the ethical concern relating to the second OKR is to use a very large and diverse training data set to cover as many bases and edge cases as possible. Another safeguard for this concern could be providing the user with other educational resources that we think can help them improve their form based on what the algorithm thinks is wrong with it. This would allow the user to cross-reference what our algorithm thinks they can improve with guides/videos that go more in-depth on what they can change.

### c. Implement data encryption techniques and limit what can be viewed by the app
A safeguard for storing user’s data is that we can integrate encryption and decryption using AES (the advanced encryption standard) and store data locally on users’ phones. The program will only allow the camera to detect objects with a maximum range of 5 feet, thus limiting the potential amount of people being analyzed in the background. Furthermore, once the object is focused on a subject, everything else will be blurred. 