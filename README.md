# greeting-trial

The application uses a component-based architecture with explicit dependencies between components. Files are organized by feature.
Frontend: none (web API only). The sample feature serves a greeting at `GET /api/greeting?name=Anna`.

```bash
dotnet build GreetingTrial.slnx
dotnet test GreetingTrial.slnx
dotnet run --project backend/GreetingTrial.Host
```

