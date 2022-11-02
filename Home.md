.Net blazor two hosting model (we only care about blazor server)
- wasm - can look up about it 
- server 
   - performance better and more secure 
   - Always need internet 

Blazor lifecycle - https://learn.microsoft.com/en-us/aspnet/core/blazor/components/lifecycle?view=aspnetcore-6.0
Blazor server - uses SignalR for real-time update for pages

project structure 
- wwwroot - CSS, js, and images 
-Pages (treat them as components)
- App.razor - Route component that handles the pages url and links up to the main layout

Blazor component aka razor component
- Reuse code or even shared between projects (class library)
- Had C# as one file or split out 
- Use C# features in components like property, functions, parameter, event callbacks etc
- Two blinding so data are updated instantly

Blazor and Javascript interaction
jsinterop -call javascript using c#

Authentication
- api interaction call endpoint method 

css framework 
- Bootstrap (successfully added) -  might give us more flexibility 
- other prebuilt components : mudblazor, synfusion and radzen 

