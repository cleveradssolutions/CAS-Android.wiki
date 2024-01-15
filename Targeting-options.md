> :zap: Before you start  
> Make sure you have correctly [Initialize SDK](Initialize-CAS).
***

## Targeting options

You can now easily tailor the way you serve your ads to fit a specific audience!  
You’ll need to inform our servers of the users’ details so the SDK will know to serve ads according
to the segment the user belongs to.

## User Age

Set user age. Limitation: 1-99 and 0 is 'unknown'.

```java
CAS.getTargetingOptions().setAge(12);
```

## User Gender

Set user gender.

```java
CAS.getTargetingOptions().setGender(TargetingOptions.GENDER_MALE);
```

## User Location

Set the user's current location. Location data is not used to CAS; however, it may be used by third
party ad networks.

```java
CAS.getTargetingOptions().setLocation(userLocation);
```

> [!WARNING]  
> Do not use Location just for advertising. Your app should have a valid use case for it as well.

## App Keywords

Set a list of keywords, interests, or intents related to your application. Words or phrases describe
the current activity of the user for targeting purposes.

```java
CAS.getTargetingOptions().setKeywords(keywords);
```

## App Content URL

Set the content URL for a website whose content matches the app's primary content. This website
content is used for targeting and brand safety purposes. Limitation: max URL length 512.

```java
CAS.getTargetingOptions().setContentUrl(contentUrl);
```