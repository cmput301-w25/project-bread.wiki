
Navigation Bar Reference
- Link: https://www.youtube.com/watch?v=jOFLmKMOcK0 
- Date: 27/02/2025
- Files used: activity_home_page.xml, HomePage.java
- Code block: majority of activity_home_page, replaceFragment method in HomePage

Finding Current User
- Link: //https://firebase.google.com/docs/auth/android/manage-users 
- Date: 28/02/2025
- Used in HistoryFragment.java and MoodEventArrayAdapter.java files 
- Code used: FirebaseUser currentUser = FirebaseAuth.getInstance().getCurrentUser();

Turning Date Object Into String
- Link: //https://stackoverflow.com/questions/5683728/convert-java-util-date-to-string 
- Date: 01/03/2025
- Files used: HistoryMoodEventArrayAdapter
- Code: Format formatter = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");String s = formatter.format(eventDate);holder.date.setText(s);

Foundation for Function That Actively Listens for Mood Events
- Link: //https://firebase.google.com/docs/firestore/query-data/listen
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

Image Upload Testing
- Prompt: "can you generate a UI test for uploading an image in android studio"
- Date: 23/03/2025
- File: MoodEventAddTest.java
- Code:     
    @Rule
    public ActivityScenarioRule<MainActivity> activityRule =
            new ActivityScenarioRule<>(MainActivity.class);

    @Before
    public void setUp() {
        Intents.init();
    }

    @After
    public void tearDown() {
        Intents.release();
    }

    @Test
    public void testUploadImage() {
        // Create a mock image URI
        Uri imageUri = Uri.fromFile(new File(
            ApplicationProvider.getApplicationContext().getCacheDir(), "test_image.jpg"));

        // Create an intent with the mock image
        Intent resultData = new Intent();
        resultData.setData(imageUri);
        Instrumentation.ActivityResult result =
                new Instrumentation.ActivityResult(Activity.RESULT_OK, resultData);

        // Stub the image picker intent
        Intents.intending(IntentMatchers.hasAction(Intent.ACTION_PICK)).respondWith(result);

        // Click the upload button
        onView(withId(R.id.uploadButton)).perform(click());

        // Assert the image is displayed in imageView (assumes it's updated after upload)
        onView(withId(R.id.imageView)).check(matches(isDisplayed()));
    }
  * I then personalized it to our code

