# Self-contained relay image. Build context is THIS directory (src/), which holds
# Program.cs + Relay.csproj + module_bindings/ — so the build never reaches outside
# the context (the original all-in-one Dockerfile referenced ../companion and broke).
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY Relay.csproj .
RUN dotnet restore
COPY . .
RUN dotnet publish Relay.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/runtime:8.0
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "PulsarRelay.dll"]
