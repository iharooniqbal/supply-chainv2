SUPPLY CHAIN RISK SIMULATOR — CUSTOMER WEB VERSION

Files:
- index.html: complete browser-based app (this is the website homepage)
- sc_simulator.py: original Python simulation / research implementation
- results/: original sample outputs

The customer-facing app runs entirely in the browser. Customers do not need Python,
an account, or an installation. Each customer can open the same public website link
and run their own scenarios. Their calculations remain in their own browser session;
this version does not collect or save customer data to a central database.

PUBLISH A FREE PUBLIC LINK WITH GITHUB PAGES
1. Sign in to GitHub and create a new public repository, e.g. supply-chain-simulator.
2. Upload index.html (and optionally the other included files) to the repository root.
3. Open repository Settings -> Pages.
4. Under Build and deployment, choose "Deploy from a branch".
5. Select branch "main" and folder "/ (root)", then Save.
6. Wait for GitHub Pages to publish. Your shareable link will be:
   https://YOUR-GITHUB-USERNAME.github.io/supply-chain-simulator/

You can share that one link with every customer. Customers can use it on mobile
or desktop without downloading the ZIP.

IMPORTANT
- This is a scenario-planning tool, not a guarantee or a substitute for professional
  logistics, food-safety, or financial advice.
- Example inputs are illustrative. Customers should enter their own validated data.
- The current model displays monetary values in USD.
- The web version runs locally in each visitor's browser; it does not include customer
  accounts, centralized storage, payment processing, or an admin dashboard.

V2 NOTES
- Still a single static file: upload index.html to GitHub Pages as before.
- Live data comes straight from the visitor's browser to Open-Meteo (weather) and
  GDELT (news). No keys, no server, nothing stored centrally. Both are free
  public services with fair-use limits; if either is down the app shows sample data.
- Settings (sliders, theme, added shipments) are saved only in the visitor's own browser.
