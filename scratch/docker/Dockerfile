FROM python:3.12-slim
RUN pip install --no-cache-dir torch --index-url https://download.pytorch.org/whl/cpu
RUN pip install --no-cache-dir flask
RUN pip install --no-cache-dir numpy
WORKDIR /workspace
CMD ["python"]