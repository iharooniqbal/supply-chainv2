SUPPLY CHAIN RISK SIMULATOR  (v2: simulator + map + tracking + weather + news)
==============================================================================
1) Web app: double-click index.html. No install, no account.
   Tabs:  Simulator | Map & Tracking | Weather | News
   - Works fully offline. Weather and news need internet; without it the app
     shows clearly labelled SAMPLE data and keeps working.
   - Tracking is a DEMO: positions and reefer temperatures are simulated along
     real sea lanes. Connect a real GPS/AIS feed to track actual cargo.
   - "Use in simulator" (Weather tab) raises delay frequency from live weather risk.
2) Python simulator (full analysis, plots, CSV; unchanged from v1)
       pip install numpy scipy matplotlib
       python sc_simulator.py --paths 40000 --out results
Files: index.html (web app) | sc_simulator.py | results/ (example outputs)
All parameters are examples. Replace them with your own data before real decisions.
