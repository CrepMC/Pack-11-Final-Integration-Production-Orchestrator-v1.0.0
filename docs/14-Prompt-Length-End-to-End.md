# 14 — Prompt Length End-to-End

T09 exact final string <= configured target (3800 default), hard max 4000.

Generation adapter revalidates the exact outgoing string.

Never truncate at boundary.
Never assume upstream character count remains valid after wrapper injection.
