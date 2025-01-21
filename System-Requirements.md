## **MVP**

### **FRs**

1. **The system shall allow users to authenticate themselves**
   * **User Stories**
     * **US1** - As a dentist, I want to log into the system, so that I can manage my work slots for the day. #6
     * **US2** - As a dentist, I want to sign up for the system as a dentist, so that I can access features available to me as a dentist. (Make sure they write what clinic they are in so that it auto-adds to the maps) #6
     * **US3** - As a patient, I want to register into the system as a patient, so that I can access features available to me as a patient. #6
     * **US4** - As a patient, I want to log into the system, so that the application can remember my details and my previous preferences. #6
2. **The system shall allow users to interact with the appointments in the schedule**.
   * **User Stories**
     * **US5** - As a patient, I want to view available appointment timings of a dentist, so that I can choose a convenient time for myself. #9
     * **US6** - As a patient, I want to book an appointment, so that I can fix my teeth. #9
     * **US39** - As a developer, I want the system to handle multiple bookings, so that the system does not cause problems when two patients book the same slot. #16
     * **US7** - As a patient, I want to cancel my appointment, so that I do not get charged for the appointment. #16
     * **US8** - ~~As a patient, I want to reschedule my appointment, so that I do not waste my dentist’s time.~~ (Removed)
     * **US9** - As a dentist, I want to be able to cancel my patients’ appointments so that I can leave the clinic in case of an emergency #16
     * **US10** - As a dentist, I want to see the upcoming appointments, so that I can see how my day will look like. #16
3. **The system shall allow users to interact with the work shifts in the schedule**
   * **User Stories**
     * **US11** - As a dentist, I want to set the available time I want to work so that my workmates understand that I work at this time. #9
     * **US12** - As a dentist, I want the system to indicate when an available slot has been booked so that I know when my patient books an appointment. #12
     * **US13** - As a dentist, I want to cancel my work shift so that I can stay at home when I am sick. (canceling a slot cancels all appointments and notifies patients) #16
4. **The system shall notify users of the appointment status**
   * **User Stories**
     * **US14** - As a patient, I want to receive a confirmation of the appointment, so that I can verify the appointment. #12
     * **US15** - As a patient/dentist, I want to receive a reminder before the appointment, so that I do not miss the appointment. #12
     * **US16** - As a patient, I want to receive a notification of cancellation if the booking by the dentist is cancelled, so that I can book another slot. #12
     * **US17**- ~~As a patient, I want to get notified if an earlier appointment is available so that I can change my appointment if I want to.~~ (Removed)
     * **US18** - As a dentist, I want to be notified whenever an appointment is booked/canceled so that I am aware of the appointment’s status. #12
     * **US19** - ~~As a dentist, I want to be notified if a patient has rescheduled their appointment in a new slot so that I am aware of when the new appointment will take place.~~ (Removed)
5. **The system shall utilize a map to allow users to view dentists**
   * **User Stories**
     * **US20** - As a patient, I want to view all clinics on a map of Gothenburg, so that I can choose to book an appointment with the dentist based on location. (Leaflet API) #10
     * **US21** - As a patient, I want to be to see a detailed view of the clinic, so that I can decide if its the correct one for me. #10
6. **~~The system shall store user actions as logs~~**
   * **User Stories**
     * **US37** - ~~As a developer, I would like to have access to the user logs, to keep track of all the actions that the user performs in the system.~~ (Removed)
     * **US38** - ~~As a developer, I would like the logging system to be able to keep track of actions from multiple users at the same time, so that I can see the actions that all the users have performed in the system.~~ (Removed)

### **NFRs**

7. **The system shall be accessible and available to different users of the system**
   * **User Stories**
     * **US24 -** As a user with a phone, I want the system to be responsive so that I can use the system on my phone. #20, #17
     * **US25 -** As a seasonal (old) patient, I want the system to be color-coded in a suitable color when booking an appointment so that I can differentiate between what is booked and not booked. #9
     * **US32 -** As a dentist, I want the system to automatically update the timings for the recently added appointment so that I know when my patient books/cancels an appointment. #16
     * **US41** - As a user, I want the system to be available during a service failure so that I can perform my tasks throughout the day without any disturbances. #22 
8. **The system shall have the foundation environment set up to allow for seamless creation of the application.**
   * **User Stories**
     * **US33 -** As a developer, I want to create a prototype of the application so that it allows me to instantly get into work, knowing that I know how the app is supposed to look. #1, #2, #4
     * **US34** - As a developer, I want to set up the system environment so that I can have a base setup where I can start creating my features. #8, #7, #11
     * **US35** - As a developer, I want to set up my CI Pipeline to ensure it automatically builds my system. #3
     * **US40** - As a developer, I want to create docker containers for my services so that I can run them consistently on different environments #13
9. **The system shall be tested under different scenarios to ensure the system is stable**
   * **User Stories**
     * **US36 -** As a developer, I want to stress-test the system to identify architectural bottlenecks. #19
     * **US39** - As a developer, I want to create and automate unit and integration testing for the system. #18

## **Extended**

### **FRs**

1. **The system shall allow users to track appointments**
   1. **User Stories**
      1. **US26** - As a patient, I want to view my previous appointments, so that I can keep track of my previous appointments. #16
      2. **US27** - As a patient, I want to see upcoming appointments, so that I can get reminded of the appointments. #16
      3. **US28** - As a dentist, I want to see my previous work shifts, so that I can keep track of my patients' previous appointments #16
2. **The system shall give the user access to their patient's medical history (has been moved to extended)**
   1. **User Stories**
      * **US22** - As a dentist, I want to have access to my patient's medical history to offer better care. (16-12-2024, Moved to Extended)
      * **US23** - As a patient, I want to be able to input my medical history so that the dentist can understand my medical concerns when going to surgery. (16-12-2024, Moved to Extended)