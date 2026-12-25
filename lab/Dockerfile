FROM python:3.13-slim-bookworm

LABEL course.student="15012008"

WORKDIR /app
ENV PYTHONUNBUFFERED=1

COPY app.py .
COPY index.html .

RUN mkdir -p /data && chown -R 10001:10001 /data
USER 10001

EXPOSE 8000
CMD ["python", "app.py"]
