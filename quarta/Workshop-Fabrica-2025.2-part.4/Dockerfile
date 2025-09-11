FROM instrumentisto/flutter:3.35.3 AS build

WORKDIR /app

RUN groupadd -r flutteruser && useradd -r -m -g flutteruser flutteruser

COPY . .

RUN flutter build web


FROM python:3.10-slim

WORKDIR /app

RUN groupadd -r flutteruser && useradd -r -m -g flutteruser flutteruser

COPY --from=build /app/build/web .

RUN chown -R flutteruser:flutteruser /app .

USER flutteruser

EXPOSE 8000

CMD [ "python3", "-m", "http.server", "8000", "--bind", "0.0.0.0" ]
