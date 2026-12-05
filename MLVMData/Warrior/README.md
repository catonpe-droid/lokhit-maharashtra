# MLVM दुष्काळ योद्धा कार्यकर्ता नोंदणी
Public frontend: https://lokhitmaharashtra.com/MLVMData/Warrior/
The frontend intentionally disables fields until the backend is configured.
1. Open https://script.google.com/ and create a NEW standalone project (do not replace the original NGO or consent script).
2. Copy the complete Code.gs from this folder. Save. Select setupWarrior_ in the editor and Run once, authorizing spreadsheet access. The execution log displays the new PRIVATE spreadsheet URL. Do not publish that spreadsheet or share it publicly.
3. Deploy > New deployment > Web app > Execute as Me > Who has access: Anyone. Authorize and copy the /exec URL.
4. Open the web app and test with invented test data (5 unique villages and consent); verify the receipt and row in the private sheet. Remove test row manually.
5. Set MLVM_WARRIOR_URL in this folder's config.js to the /exec URL. Verify the public frontend with an incognito browser and a test submission.
6. No public read endpoint is exposed; the original NGO form/database and consent system are unchanged. Email is optional; age is 18–100; five distinct villages are mandatory. Registration is not selection.
