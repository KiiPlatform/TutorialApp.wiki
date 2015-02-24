# Start

* Download Tutorial(KiiAndroidSDKTutorial.zip)
![enter image description here](https://lh3.googleusercontent.com/rdO6uwuv794wHdOwqQjPYPkwrZbkRN26XiCKrGU42Q=s0 "Screen Shot 2015-02-23 at 4.35.14 PM.png")
# Step 1

* Unzip file
![enter image description here](https://lh3.googleusercontent.com/VuIE_Gvfy8d37cfPKpgCI_IL-DHa0gCOP887oL4xCA=s0 "Screen Shot 2015-02-23 at 4.36.00 PM.png")
# Step 2

* Open Android Studio
    * If you don’t already have Android Studio, go to download page of Android Studio. (http://developer.android.com/sdk/index.html)
* Open the unzipped folder with Android Studio
    * Click the button “Open an existing Android Studio project”
    * Choose the unzipped “KiiAndroidSDKTutorial” folder 
![enter image description here](https://lh3.googleusercontent.com/t5vJBP_xQl5pWgscs-aoEyhjqPpcLSs5j1ESN0OBIA=s0 "Screen Shot 2015-02-23 at 4.36.55 PM.png")
# Step 3

* Run the project on the Android emulator or your Android device
    * Input a username & password for either Sign Up or Log In and hit either button to start.
* Follow instructions on the sample app: to create users, objects, and upload file
![enter image description here](https://lh3.googleusercontent.com/sLm_DVDFPhLm8mr3LiL1L9V71mxVCHqn1wKDy72qFQ=s0 "Screen Shot 2015-02-23 at 5.16.11 PM.png")
# Step 4

* Look at file LoginFragment.java for the code to create a user

![enter image description here](https://lh3.googleusercontent.com/qc1vV2j1yAo8N1u5g96U6gm0I5PqJxO7lVF2FAryWg=s0 "Screen Shot 2015-02-23 at 5.30.43 PM.png")
# Step 5

* Code to register a user
```java
public void onSignupButtonClicked(View v) {
    InputMethodManager imm = (InputMethodManager) activity
                getSystemService(Context.INPUT_METHOD_SERVICE);
    imm.hideSoftInputFromWindow(v.getWindowToken(), 0);

    setFragmentProgress(View.VISIBLE);

    String username = mUsernameField.getText().toString();
    String password = mPasswordField.getText().toString();
    try {
        KiiUser user = KiiUser.createWithUsername(username);
        user.register(callback, password);
    } catch (Exception e) {
        setFragmentProgress(View.INVISIBLE);
        showAlert(R.string.operation_failed, e.getLocalizedMessage(), null);
    }
}
```
# Step 6

* Hit button “Create KiiObject” in application, check dev portal(inside buckets - tutorial)
![enter image description here](https://lh3.googleusercontent.com/ac9hy_fGRLtSz9L2fJMX9NZIgijKfceUHSfWhnODsg=s0 "Screen Shot 2015-02-23 at 5.22.57 PM.png")

# Step 7

* Look at file KiiObjectCreateFragment.java for the code to create an object
![enter image description here](https://lh3.googleusercontent.com/4sH1OHj4Gvy2hcvWTK8TNKUkjIJd4b6IxrQFwO6o3g=s0 "Screen Shot 2015-02-23 at 5.32.20 PM.png")
# Step 8

* Code to create objects
```java
public void onCreateObjectButtonClicked(View v) {
    setFragmentProgress(View.VISIBLE);
    KiiBucket bucket = Kii.bucket(AppConstants.APP_BUCKET_NAME);
    KiiObject object = bucket.object();
    object.set("score", (int) (Math.random() * 100));
    object.save(new KiiObjectCallBack() {

        @Override
        public void onSaveCompleted(int token, KiiObject object,
                Exception exception) {
            setFragmentProgress(View.INVISIBLE);
            if (exception == null) {
                final String uri = object.toUri().toString();
                AlertDialogFragment.AlertDialogListener listener = new AlertDialogFragment.AlertDialogListener(){
                    @Override
                    public void onAlertFinished() {
                        Bundle args = new Bundle();
                        args.putString("object_uri", uri);
                        Fragment fragment = new KiiObjectAttachFileFragment();
                        fragment.setArguments(args);
                        FragmentTransaction ft = getFragmentManager()
                                .beginTransaction();
                        ft.replace(R.id.mainFragment, fragment);
                        ft.addToBackStack(null);
                        ft.commit();
                    }
                    
                };
                DialogFragment newFragment = AlertDialogFragment
                        .newInstance(
                                R.string.create_object,
                                "Object creted successfully. \nNow lets attach a file to the object!",
                                listener);
                newFragment.show(getFragmentManager(), "dialog");
            } else {
                if (exception instanceof CloudExecutionException)
                    showAlert(Util
                            .generateAlertMessage((CloudExecutionException) exception));
                else
                    showAlert(exception.getLocalizedMessage());
            }
        }
    });
}
```
# Step 9

* Hit button “Attach File” in application, check dev portal (data browser)
    * you can download the uploaded image/jpeg file or open the file from browser by a generated publishing url of this data.
![enter image description here](https://lh3.googleusercontent.com/83RXVDdGUY3MUG3JUl6YZGNVEHUH9w2Hd27156_f-A=s0 "Screen Shot 2015-02-23 at 5.23.47 PM.png")
# Step 10

* Look at file KiiObjectAttachFileFragment.java for the code to handle files
![enter image description here](https://lh3.googleusercontent.com/bAcOP0rXZUPKAJXpdV6FTw2P2wCiUQHNegOnl70f4Q=s0 "Screen Shot 2015-02-23 at 5.34.43 PM.png")
# Step 11

* Code to create and upload a file
```java
private void uploadFile(String path) {
    KiiObject object = KiiObject.createByUri(Uri.parse(objectUri));
    File f = new File(path);
    KiiUploader uploader = object.uploader(this.activity, f);
    uploader.transferAsync(new KiiRTransferCallback() {

        @Override
        public void onStart(KiiRTransfer operator) {
            setFragmentProgress(View.VISIBLE);
        }

        @Override
        public void onTransferCompleted(KiiRTransfer operator, Exception e) {
            setFragmentProgress(View.INVISIBLE);
            if (e == null) {
                AlertDialogFragment.AlertDialogListener listener = new AlertDialogFragment.AlertDialogListener(){
                    @Override
                    public void onAlertFinished() {
                        FragmentTransaction ft = getFragmentManager()
                                .beginTransaction();
                        ft.replace(R.id.mainFragment, new SummaryFragment());
                        ft.addToBackStack(null);
                        ft.commit();
                    }
                };
                DialogFragment newFragment = AlertDialogFragment
                        .newInstance(
                                R.string.attach_file,
                                "File attached successfully!\nNow lets check what we have done!",
                                listener);
                newFragment.show(getFragmentManager(), "dialog");
            } else {
                Throwable cause = e.getCause();
                if (cause instanceof CloudExecutionException)
                    showAlert(Util
                            .generateAlertMessage((CloudExecutionException) cause));
                else
                    showAlert(e.getLocalizedMessage());
            }
        }
    });
}
```
# End 

Congratulations!

You have successfully completed the Android Tutorial and you are now ready to create your app.
  
