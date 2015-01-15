# Overview

RestSharp.Portable is a portable library with classes similar to [RestSharp](http://restsharp.org/).

# License
[BSD 2-Clause License](BSD 2-Clause License)

# Features

* Portable
* Async API
* API very similar to [RestSharp](http://restsharp.org/)
* Configurable content encoding support
* OAuth 1.0 support
* OAuth 2.0 support

## Supported platforms

* .NET Framework 4
* .NET for Windows Store apps
* .NET Native
* Windows Phone 8
* Silverlight 5
* Xamarin.Android
* Xamarin.MonoTouch (old API)
* Xamarin.iOS
* Portable Class Libraries

# Roadmap

* Support for [SOCKS proxies](https://github.com/fubar-coder/RestSharp.Portable.Socks) is in the works
* More ideas and pull requests are welcome :)

# Dependencies

## Core library

* [Microsoft HTTP Client Libraries](https://www.nuget.org/packages/Microsoft.Net.Http/)
* [JSON.NET](http://json.codeplex.com/)
* [Microsoft Async](https://www.nuget.org/packages/Microsoft.Bcl.Async/)

## Encodings

* [Microsoft Compression](https://www.nuget.org/packages/Microsoft.Bcl.Compression/)

## OAuth 1.0

* [Bouncy Castle PCL](https://www.nuget.org/packages/Portable.BouncyCastle/)

# Small example

The following is an example to get the ticker from the bitstamp.net website.

## The result class

```csharp
public class TickerResult
{
    public decimal Last { get; set; }
    public decimal High { get; set; }
    public decimal Low { get; set; }
    public decimal Volume { get; set; }
    public decimal Bid { get; set; }
    public decimal Ask { get; set; }
}
```

We use the class with:

```csharp
using (var client = new RestClient(new Uri("https://www.bitstamp.net/api/"))) {
    var request = new RestRequest("ticker", HttpMethod.Get);
    var result = await client.Execute<TickerResult>(request);
}
```
