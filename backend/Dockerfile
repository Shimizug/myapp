FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# csproj だけ先にコピーして restore
COPY ["Api/Api.csproj", "Api/"]
WORKDIR /src/Api
RUN dotnet restore "Api.csproj"

# 残りをコピーして publish
WORKDIR /src
COPY ["Api/", "Api/"]
WORKDIR /src/Api
RUN dotnet publish "Api.csproj" -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .
EXPOSE 8080
ENTRYPOINT ["dotnet", "Api.dll"]
