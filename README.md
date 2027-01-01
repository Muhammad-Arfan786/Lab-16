# Lab 16 – Constructor Dependency Injection

A C# console application demonstrating Constructor Dependency Injection.

## Project files
- `IMessageSender`: common message-sender interface.
- `EmailSender`: email implementation.
- `SmsSender`: alternate SMS implementation.
- `MessageService`: receives `IMessageSender` through its constructor.
- `Program`: creates `EmailSender` and injects it into `MessageService`.

## Run
`dotnet run --project ConstructorDI.csproj`

To use SMS instead, replace `new EmailSender()` with `new SmsSender()` in `Program.cs`.
