# Supertext Umbraco demo: Umbraco 18 + Clean 8 starter kit (EN, DE-CH, FR-CH, IT-CH) + this package.
# Build context is the repository root:
#   docker build -f demo/Dockerfile -t supertext-umbraco-demo .
# State (SQLite database, media) lives in /data (mount a volume). See docs/DEVELOPER.md -> Demo.

FROM mcr.microsoft.com/dotnet/sdk:10.0@sha256:aff8e56307cc2389d1b07d60a2d9512402361d445be6e24630e1edf89ae50bcd AS build
WORKDIR /src
COPY lib/ lib/
COPY src/ src/
COPY demo/SupertextDemo/ demo/SupertextDemo/
RUN dotnet publish demo/SupertextDemo/SupertextDemo.csproj -c Release -o /app -p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0@sha256:e4f02c02f087efd118ac2d279306df7ef2c686945dd9e42e53a5666564830cd7
WORKDIR /app
COPY --from=build /app .
COPY demo/entrypoint.sh /usr/local/bin/umbraco-entrypoint
RUN chmod +x /usr/local/bin/umbraco-entrypoint

# Railway terminates TLS at its proxy; trust X-Forwarded-Proto so Umbraco sees HTTPS
# (the backoffice login requires it).
ENV ASPNETCORE_URLS=http://+:8080 \
    ASPNETCORE_ENVIRONMENT=Production \
    ASPNETCORE_FORWARDEDHEADERS_ENABLED=true \
    DOTNET_CLI_TELEMETRY_OPTOUT=1

# No VOLUME instruction: Railway rejects it and mounts its own volume at /data.
# nosemgrep: missing-user-entrypoint -- demo image only: the entrypoint prepares the Railway volume, which is owned by root
ENTRYPOINT ["umbraco-entrypoint"]
