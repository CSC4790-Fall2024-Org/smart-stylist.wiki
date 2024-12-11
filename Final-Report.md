**1. Final Artifact links**  
[1.1 Final Abstract with Project Title and Team Member Names – Link or copy the one submitted to final-presentation-2024 ](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Project-Abstract-%E2%80%90-Smart-Stylist-%E2%80%90-Mackenzie-Gallagher-and-Emily-Amirata)  
[1.2 Final Poster – Link to it in final-presentation-2024  ](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/poster/SmartStylist%20Poster-120324-0920.jpg)  
[1.3 Lightning Talk – Link to it in final-presentation-2024    ](https://github.com/CSC4790-Fall2024-Org/final-presentation-2024/blob/main/lightning-talk/Smart%20Stylist%20Lightning%20Talk.pptx)  
[1.4 Project Management – Link to GitHub Project or Trello board.     ](https://github.com/orgs/CSC4790-Fall2024-Org/projects/18)  
[1.5 Final Demo Video – Link to OneDrive folder that contains video.   ](https://villanova-my.sharepoint.com/personal/koberm01_villanova_edu/_layouts/15/onedrive.aspx?e=5%3Ae50b0ff4e9344c00a334cac52c041e8b&sharingv2=true&fromShare=true&at=9&CT=1733955787773&OR=OWA%2DNT%2DMail&CID=eb0e29fe%2D34ee%2D60ae%2D09b6%2D7319785f8edb&id=%2Fpersonal%2Fkoberm01%5Fvillanova%5Fedu%2FDocuments%2F2024%20Senior%20Projects%2F14%2DSmartStylist&FolderCTID=0x012000B70BE31F53831540A470AE4DBB616FA0&view=0) 


**2. Requirements**  
2.1 Key User Stories    
| User Story | Status | 
| ------------- | ------------- |
| [As someone who is indecisive, I want to pick out my own outfits ahead of time from my wardrobe and save them for upcoming weeks](https://github.com/CSC4790-Fall2024-Org/smart-stylist/issues/65)  | Met  *Shallow Trench | 
| [As someone who works in an office, I want to be able to save both business and casual outfits](https://github.com/CSC4790-Fall2024-Org/smart-stylist/issues/66) | Met  *Shallow Trench  | 
|  [As someone who has difficulty taking the perfect desired photo the first time, I want to be able to upload photos of my clothing from my camera roll to avoid having to take the photo in the application.](https://github.com/CSC4790-Fall2024-Org/smart-stylist/issues/45)| Met |
| [As someone who uses Samsung products, I want the application to be available to me, so that I can still use the application to generate my outfits](https://github.com/CSC4790-Fall2024-Org/smart-stylist/issues/9) | Met  | 
| [As someone who works in an office, I want the AI to recognize that when I want an outfit for work it has to follow "business casual" standards](https://github.com/CSC4790-Fall2024-Org/smart-stylist/issues/35) | Deferred | 
| [As someone who is indecisive, I want the AI to give me a short explanation of why I should wear that outfit](https://github.com/CSC4790-Fall2024-Org/smart-stylist/issues/34) |  Deferred | 
| [As someone who lays out my outfit the night before, I would like the AI to be able to generate my outfit the night before and still input the criteria for tomorrow](https://github.com/CSC4790-Fall2024-Org/smart-stylist/issues/32) | Deferred  |  

2.2 Requirements Analysis Artifact  
[Release 1 - artifact    ](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Feasibility-%E2%80%90-Software)  


**3. Scope Adjustments**  
A scope adjustment we made was deciding not to incorporate the AI in our app this semester. We ran into issues with Expo that pushed back our time line, and we wanted to spend more time enhancing the current user experience rather than trying to add a new AI API. We got positive results when using ChatGPT-4o with test case scenarios we ran using a prompt for the AI and items in our virtual closet. 

**4. Risks**  
[Risk Identification ](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Risk-Identifications)  


**5. Design**  
5.1 Design Narrative   
The user starts by opening the application to a home page that has brief instructions on how to use the app. The homepage also contains three different tabs on the bottom that direct a user to the Photo Upload page, the Wardrobe page, and the Outfit page. The Photo Upload page contains a place to upload items of a users clothing that is stored into Firebase, the Wardrobe page contains all of the uploaded photos of clothing and allows users to build outfits that are saved in Firestore, and the Outfits page contains the user's saved outfits.    
5.2 Design Diagram(s).   
[Link to updated design diagram ](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Final-Design-Diagram)


**6. Implementation**  
6.1 Development Environment  
[Link to the tech stack ](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Tech-Stack)    
6.2 Implementation Challenges    
The Outfit page would not automatically refresh like the Wardrobe page, so in order to see new outfits they have saved they had to leave the app. We were able to fix this for the final release by adding a touchable opacity to refetch the items from firebase. Another aspect we struggled with was getting the images uploaded in the app to save to firebase. We were able to use Firebase and Firestore Storage to save the image, image description, outfit, and outfit description. The AI element we wanted to include in our initial scope of our application was not connecting to Firebase. From what we tried, the OpenAI API was having a very difficult time accessing the metadata of the images, which is where the image description is stored. We took the AI implementation out of our project for now to focus on the rest of the application.  
6.3 Code Samples  
[Link to two or more small code snippets for key aspects of project.](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Code-Samples-of-Key-Project-Aspects)
6.4 User Interface  
[Link to the user interface of application.  ](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/User-Interface)

 
**7. Testing**  
7.1 Test Scenarios  
[Link to the table of test scenarios from Release 3](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Test-Scenarios)  
7.2 Alpha Test Results  
[Link to the alpha test report from Release 3  ](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Alpha-Testing)  
7.3 Known Issues  
We have no known issues at this time.  

  
**8. Future Plans for the Project**  
We want to continue to work on this project and an AI component. This would allow a user to enter a prompt with the occasion they need an outfit for, and the AI would pull items uploaded to their wardrobe for them to wear based on that description. We did research and want to use an OpenAI API to do this implementation. It will be added to the app as a new page in the app. We would release it to the market if we are able to keep up with new features.  


**9. Project Retrospective**  
[Project Retrospective ](https://github.com/CSC4790-Fall2024-Org/smart-stylist/wiki/Project-Retrospective)