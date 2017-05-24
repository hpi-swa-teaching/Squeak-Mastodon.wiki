Mocking the Web Client in Squeak
==================

## Mocking in general

The reason why mocking is needed in testing is very simple: To avoid expensive and slow requests in tests, because we want tests to be fast. 
An example for such a request is the http request.

This is done by injecting specific constant parameters, that include a correct server response.

## The Twitter API Tests 

The `STTwitterApi` has to communicate with the server and does that by using the `WebClient`, the Http client in Squeak.

#### So how is the mocking solved in SmallTweet?

The `STTwitterApiTest` class has a message `setUp` that initializes a `STTwitterApi` object with dummy test data 
       
         twitterApi := STTwitterApi consumerKey: 'a key' consumerSecret: 'a secret' accessToken: 'a token' accessTokenSecret: 'a token secert'.

and sets the instance variable webClient to a new `WebClientMock` object. 
       
         twitterApi webClient: WebClientMock new.

The `WebClientMock` is a subclass of `WebClient` and therefore inherits its understood messages additionally it understands a message `mock:with:`, where the instance variables are set to the parameters.

         mock: aUrlString with: aContentString
	      mockUrl := aUrlString.
	      mockContent := aContentString.

There are several `STTwitterApiTest` tests that use the mock. 

#### Let's look at `testCurrentUser` as an example. 

It sends `mock:with:` with a part of a Url and response Json String.

        **testCurrentUser**
	     | user result |
	     twitterApi webClient mock: '/1.1/account/verify_credentials.json' with: Fixture currentUserJsonResponse.

`Fixture` is a class inside the `SmallTweetTests` package that organizes different constants on Class Side.
These constants are strings with the content of http responses to different requests.

The message `currentUser` message returns a `STUser` object, if the parsed response is not nil.

         result := twitterApi currentUser.
         user := result value.

Now one has to find the criteria that unambiguously identifies the user object. In this case there is a success when the result is not nil (`isSuccess`) and the user id and screen name are as expected.

         self assert: result isSuccess.
	 self assert: user id equals: 38895958.
	 self assert: user screenName equals: 'theSeanCook'.

Since the `currentUserJsonResponse` was used as the mocked response, the values can be verified by looking up the Json attributes `id` and `screenName` and use these as our expected results.


