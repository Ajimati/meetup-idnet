# A ID reader .NET take on marketplace meetup check

Lets two people confirm each other before a sale meetup. Built for ID reader .NET in C#.

Each party verifies a selfie in-app so both know the other matches their profile photo.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Getting started

1. Start the document service on port 8082.
2. Run `dotnet run` and open the address the console shows.
3. Use flat, evenly lit photos of documents when you test.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The document service returns raw JSON, not a wrapper. Check `errorCode` first.

## Full pipeline

I trimmed this down from the FaceOnLive [idv-agent](https://github.com/faceonlive/idv-agent); grab that if you want the complete version.

This is example code, not production. Tune the thresholds before shipping.
