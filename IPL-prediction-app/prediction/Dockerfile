FROM python:3.12-slim

WORKDIR /app

# requirements.txt lives under ipl-project/prediction relative to build context
COPY IPL-prediction-app/prediction/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# copy the rest of the app
COPY IPL-prediction-app/prediction/ ./

ENV FLASK_APP=app.py
CMD ["gunicorn", "-b", "0.0.0.0:80", "app:app"]

