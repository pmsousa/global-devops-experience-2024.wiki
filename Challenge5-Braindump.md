# Challenge 5 - Braindump

OK, so in my pull request you can find the file parser I wrote last nght. It already includes the Semantic Kernel Libaries and the only thing that neds to be done is write the right prompts for the AI and we have the solution.

I found this amazing BlogPost by some dude called Duncan Roosma, that describes all we need to do. He is doing it for cars, but it is exactly what we need, but now for our concerts. Here is the [Post](https://roosma.dev/p/parsing-unstructured-data-with-semantic-kernel/)

I used it as my inspiration. 

## Parsing
You will find the C# class called `EventFileParser` and it contains a method called `Parse`.
This method breaks up the file we are reading from storage and then gives us chunks that can be processed by the LLM.

The only thing you need to do is come up with the right prompts for the System prompt and voilla, our unparsable file will turn into a json string we can process.

Here is the text I want you to convert:

```
On the cusp of midnight, when the world slips into the unseen wavelengths of the 10th of January 2024, at the crucible of electrifying symphony known as Qudos Bank Arena, a rendezvous christened "Reverie Rendezvous" is to be unfurled like an unseen spectrum beneath the celestial garnish by none other than the cabal of artists recognized globally as BTS, at a ticket price that mirrors the Indian arithmetic of 144, bathing us all in ultraviolet lights cascading to an unheard rhythm.
```

And you see pure magic!

## Chunking
We also need to do the same with our files and create chunks we can feed into the model. Since we never know how long the files will be we need to break it up. I already created the `Chunk` function, you'll only need to experiment a bit with the prompt to apply this to our files and put it in as a string for the `Template` property.

I suggest you follow [Duncans Blogpost](https://roosma.dev/p/parsing-unstructured-data-with-semantic-kernel/) and use GitHub Copilot to help you experiment to get the prompts just ok. You will find it is quite similar.

Oh and here you can find more information about [Semantic Kernel](https://learn.microsoft.com/en-us/semantic-kernel/) if you want to learn more about the posibilities it has.

## Plugins
Oh yeah, before I forget, we of course want all tickets to be in USD currency. I looked at the files and I see all kinds of currencies in there. For this you can use a so called Plugin and register this with the Kernel. The moment it needs to do a conversion, it will call this function and you can implement the way you want to convert it. I found this free Currency converter API that we can use and call it andget USD values back. This is the one I mean: https://freecurrencyapi.com/.

It is simple, create an `HttpClient` and call the api and register the plugin with the kernel. Easy Peasy ;-).

Oh and you can always ask Copilot to tell you how to write the code ...

> Note To get a token from Azure OpenAI we use our own central proxy at https://openai.globoticket.com/event/2bbe-5922. You can go to it and authenticate with your GitHub Account. The 'Login in with GitHub' is on the top right. After registering you can scroll down and find the url and API token you can use to connect to our API: 
> ![Screenshot of the token and API](Images/OpenAIProxy.png) 

The you need to copy the API key and put this in the code space environment variable OPENAI-KEY. This is done by creating a new repository secret in the settings of the repo as shown in the below image. 

![alt text](Images/image.png)

After saving the variable, you will see the following pop-up apear in your code space

![alt text](Images/image-popup.png)

make sure you click the reload and apply, so you have the secret in your working environment.
Don't worry, the reload will not lose any data, the codespace will restart and you have everything available as it was before the restart.

You can run the application from the command-line by typing:
`dotnet run eventImporter.csproj`
This will show you the output of the results in the console.









