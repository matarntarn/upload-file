FROM python:3.13.7-trixie
RUN apt-get update && apt-get install -y \
    tesseract-ocr \
    libtesseract-dev \
    tesseract-ocr-tha \
    tesseract-ocr-eng \
    poppler-utils \
    libjpeg-turbo-progs

RUN pip install --upgrade pip
#RUN pip install pytesseract pillow pdf2image 

RUN mkdir /usr/src/app/
COPY . /usr/src/app/
WORKDIR /usr/src/app/
EXPOSE 5000
RUN pip install -r requirements.txt
CMD ["python", "app.py"]

