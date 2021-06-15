You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according to the segment the user belongs to.

```java
// Set user age. Limitation: 1-99 and 0 is 'unknown'
CAS.getTargetingOptions().setAge(12)
// Set user gender
CAS.getTargetingOptions().setGender(TargetingOptions.GENDER_MALE)
// The user's current location.
// Location data is not used to CAS; however, it may be used by third party ad networks.
// Do not use Location just for advertising.
// Your app should have a valid use case for it as well.
CAS.getTargetingOptions().setLocation(userLocation)
```