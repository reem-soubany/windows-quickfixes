# Printer Ghost Queues

**Symptom:** Old printer names show, jobs stuck.

**Fix:**
- Remove device in Settings → Bluetooth & devices → Printers & scanners
- Clear spooler:
  1) Stop service “Print Spooler”
  2) Delete `C:\Windows\System32\spool\PRINTERS\*`
  3) Start “Print Spooler”
- Re-add printer; test page

**Verification:** No stuck jobs, only current printer visible.

_Last tested: Nov 2 2025_
