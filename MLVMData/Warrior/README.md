# Existing MLVMData NGO project integration
Public frontend: https://lokhitmaharashtra.com/MLVMData/Warrior/
1. In the existing Apps Script project MLVMData NGO, add a new Script file named Warrior (Warrior.gs). Copy the entire Warrior.gs from this directory. Do NOT paste the standalone Code.gs from this directory; do not delete ConsentBridge.gs.
2. In the existing Code.gs change only the existing doGet signature and insert the route at its start:
```js
function doGet(e) {
  if (e && e.parameter && e.parameter.form === 'warrior') {
    return warriorPage_();
  }
  // Keep ALL existing doGet body unchanged here.
}
```
3. Save, select setupWarriorDatabase in the editor and Run once as project owner. Authorize if needed. The execution log prints the private database URL; keep it private. Re-running is idempotent.
4. Deploy > Manage deployments > existing Web app > Edit > New version > Deploy. Retain Execute as Me and existing access. Existing /exec URL should stay the same.
5. Test the existing /exec (NGO form) and /exec?form=warrior (Warrior form). Submit invented test data, verify the private database row, remove the test row. Also test consent functionality.
6. Set window.MLVM_WARRIOR_URL in config.js to the verified /exec?form=warrior address. Until then the public link is preview-only. The independent database avoids changing or exposing the NGO sheet. Email optional; age 18–100; ten distinct villages mandatory.

## 10-village update (existing deployments)
Replace only Warrior.gs with the current version. Run setupWarriorDatabase once before deploying a new version of the existing web app. This adds five headers to W:AA in the existing private Warrior sheet; A:V and previous records are preserved. The updated form requires ten distinct village names. Test with invented data and verify the resulting row before sharing the public link. No edit to Code.gs or ConsentBridge.gs is required.
