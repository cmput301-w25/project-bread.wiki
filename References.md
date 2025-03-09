
Navigation Bar Reference
- Link: https://www.youtube.com/watch?v=jOFLmKMOcK0 
- Date: 27/02/2025
- Files used: activity_home_page.xml, HomePage.java
- Code block: majority of activity_home_page, replaceFragment function in HomePage

finding current user HistoryFragment (will fix later) and MoodEventArrayAdapter
//https://firebase.google.com/docs/auth/android/manage-users 
FirebaseUser currentUser = FirebaseAuth.getInstance().getCurrentUser();

turning date into string MoodEventArrayAdapter
//https://stackoverflow.com/questions/5683728/convert-java-util-date-to-string 
                Date eventDate = moodEvent.getTimestamp();
                Format formatter = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
                String s = formatter.format(eventDate);
                holder.date.setText(s);

help with function that updates moods actively MoodEventRepository
//https://firebase.google.com/docs/firestore/query-data/listen
listenForEventsWithParticipantRef()

updating user values SettingsFragment
https://firebase.google.com/docs/firestore/manage-data/add-data 