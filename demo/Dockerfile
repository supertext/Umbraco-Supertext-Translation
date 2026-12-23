# Supertext Umbraco demo: Umbraco 19 + Clean 19 starter kit (EN, DE-CH, FR-CH, IT-CH) + this package.
# Build context is the repository root:
#   docker build -f demo/Dockerfile -t supertext-umbraco-demo .
# State (SQLite database, media) lives in /data (mount a volume). See docs/DEVELOPER.md -> Demo.

FROM mcr.microsoft.com/dotnet/sdk:11.0@sha256:d50f6bd1a60bcc7a16eb0ea542e5663a7ddba5308a35f106c53e5c4465873831 AS build
WORKDIR /src
COPY lib/ lib/
COPY src/ src/
COPY demo/SupertextDemo/ demo/SupertextDemo/
RUN dotnet publish demo/SupertextDemo/SupertextDemo.csproj -c Release -o /app -p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:11.0@sha256:7307feb1b08419ff3d001b9f0280fbc090f5ec31f8de3caddac5b460e9e284a9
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
