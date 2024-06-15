

# Challenge 6 - Braindump

Ok, so I created a new pull request where I had the India team update the frontend code. You will find it will now call into our catalog API where there is a new controller called `EventRecommendations`. This controller already has a constructor that creates the semantic kernel instance that you can use.

The only thing you need to do is implement the method `GetRecommendations`. This method needs to query the events repository and get the events that are available in the next month.

These events are used to ask the Kernel to provide you recommendations. For this, you write a prompt that gives you the results back as a list of comma-separated event identifiers. These identifiers can be used to select the correct events from the list of events you retrieved, and then you return this as the result of the function.

In the same way as you did with the previous feature (Our AI Event Parser), you create a prompt that instructs the LLM to return this list of events that would match the customer's need based on the artist they provided as their favorite.

