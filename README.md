# project1
from fastapi import FastAPI, File, UploadFile
import pytesseract
from pdf2image import convert_from_bytes
from PIL import Image
import re
import cv2
import numpy as np

app = FastAPI()

# -------------------
# IMAGE PREPROCESSING
# -------------------
def preprocess_image(image):
    gray = cv2.cvtColor(np.array(image), cv2.COLOR_BGR2GRAY)
    blur = cv2.GaussianBlur(gray,(5,5),0)
    thresh = cv2.adaptiveThreshold(
        blur,255,cv2.ADAPTIVE_THRESH_MEAN_C,
        cv2.THRESH_BINARY,11,2
    )
    return thresh

# -------------------
# OCR PER PAGE
# -------------------
def extract_text_from_pdf(pdf_bytes):
    pages = convert_from_bytes(pdf_bytes)
    texts = []

    for page in pages:
        processed = preprocess_image(page)
        text = pytesseract.image_to_string(processed)
        texts.append(text)

    return texts

# -------------------
# LINE ITEM PARSER
# -------------------
def extract_line_items(text):
    lines = text.split("\n")
    items = []

    for line in lines:
        # Format: ItemName   Qty   Rate   Amount
        match = re.search(r"(.*?)(\d+)\s+(\d+[.,]?\d*)\s+(\d+[.,]?\d*)$", line)
        if match:
            name = match.group(1).strip()
            qty = float(match.group(2))
            rate = float(match.group(3))
            amount = float(match.group(4))

            items.append({
                "item_name": name,
                "item_amount": amount,
                "item_rate": rate,
                "item_quantity": qty
            })

    return items

# -------------------
# JSON FORMATTER (DATATHON FORMAT)
# -------------------
def build_json(pages_text, page_items):

    pagewise = []
    item_count = 0

    for idx, items in enumerate(page_items):
        pagewise.append({
            "page_no": str(idx + 1),
            "page_type": "Bill Detail",    # required by rules
            "bill_items": items
        })
        item_count += len(items)

    return {
        "total_tokens": 0,
        "input_tokens": 0,
        "output_tokens": 0,
        "data": {
            "pagewise_line_items": pagewise,
            "total_item_count": item_count
        }
    }

# -------------------
# API ENDPOINT
# -------------------
@app.post("/upload")
async def upload_bill(file: UploadFile = File(...)):
    pdf_bytes = await file.read()

    pages_text = extract_text_from_pdf(pdf_bytes)

    page_items = []
    for page_text in pages_text:
        items = extract_line_items(page_text)
        page_items.append(items)

    output = build_json(pages_text, page_items)
    return output
