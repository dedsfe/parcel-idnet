# Parcel pickup check (ID reader .NET)

Here is a ID reader .NET project in C# that handles this case. Releases a parcel only to the face that matches the order.

The collector scans their face at the counter and the match runs against the order photo.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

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

Thanks for reading. Pull requests with small fixes are fine.
