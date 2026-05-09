# Use latest stable channel SDK.
FROM dart:stable AS build

# Resolve app dependencies.
WORKDIR /app
COPY pubspec.* ./
RUN dart pub get

# Copy app source code (except anything in .dockerignore) and build CLI bundle.
COPY . .
RUN dart build cli --output /app/build --target bin/server.dart

# Build serving image from generated CLI bundle.
FROM debian:bookworm-slim
COPY --from=build /app/build/bundle/ /app/

# Start server.
EXPOSE 8080
CMD ["/app/bin/server"]
