
Navigation Bar Reference
- Link: https://www.youtube.com/watch?v=jOFLmKMOcK0 
- Date: 27/02/2025
- Files used: activity_home_page.xml, HomePage.java
- Code block: majority of activity_home_page, replaceFragment method in HomePage

Finding Current User
- Link: https://firebase.google.com/docs/auth/android/manage-users 
- Date: 28/02/2025
- Used in HistoryFragment.java and MoodEventArrayAdapter.java files 
- Code used: FirebaseUser currentUser = FirebaseAuth.getInstance().getCurrentUser();

Turning Date Object Into String
- Link: https://stackoverflow.com/questions/5683728/convert-java-util-date-to-string 
- Date: 01/03/2025
- Files used: HistoryMoodEventArrayAdapter
- Code: Format formatter = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");String s = formatter.format(eventDate);holder.date.setText(s);

Foundation for Function That Actively Listens for Mood Events
- Link: https://firebase.google.com/docs/firestore/query-data/listen
- Date: 28/02/2025
- Files: MoodEventRepository.java
- Code: Integrated pieces of code from the link into listenForEventsWithParticipantRef() method

Updating User Values in SettingsFragment
- Link: https://firebase.google.com/docs/firestore/manage-data/add-data#update-data
- Date: 08/03/2025
- Files: SettingsFragment.java
- Code: Used similar implementation in link to implement updating values in editName() method

Image Upload
- Link: https://www.youtube.com/watch?v=nOtlFl1aUCw 
- Date: 15/03/2025
- Files: AddMoodEventFragment.java
- Code: registerResult() method and pickImage() method

Underlining Text
- Link: https://stackoverflow.com/questions/10019001/how-do-you-underline-a-text-in-android-xml 
- Date: 24/03/2025
- Files: LoginPage.java
- Code: TextView txt = (TextView) findViewById(R.id.Textview1);
txt.setPaintFlags(txt.getPaintFlags() | Paint.UNDERLINE_TEXT_FLAG);

Map Test
    //https://developer.android.com/training/testing/other-components/ui-automator


//adding mood event icons to the map https://www.youtube.com/watch?v=4fExmOFKgQY

// adding map UI controls https://www.youtube.com/watch?v=y84o2kyi_eo

//https://stackoverflow.com/questions/8799290/convert-string-text-to-bitmap

passing through bundle     //https://www.youtube.com/watch?v=dh-zw64LKLg passing through bundle
