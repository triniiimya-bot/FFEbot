import os  
  
# Bot tokens  
ESCROW_BOT_TOKEN = os.getenv("ESCROW_BOT_TOKEN")  
REP_BOT_TOKEN = os.getenv("REP_BOT_TOKEN")  
  
# Admin  
ADMIN_ID = os.getenv("ADMIN_ID")  
  
if ADMIN_ID:  
    ADMIN_ID = int(ADMIN_ID)  
  
# Safety checks (prevents silent crashes)  
if not ESCROW_BOT_TOKEN:  
    raise ValueError("Missing ESCROW_BOT_TOKEN")  
  
if not REP_BOT_TOKEN:  
    raise ValueError("Missing REP_BOT_TOKEN")  
