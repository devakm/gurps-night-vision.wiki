The Night Vision module works by checking the actor's Night Vision advantage level. This macro is a toggle switch that enables/disables the corresponding spell version of the advantage and then executes a separate macro called TokenRefresh for the player controlling that token.

This macro will have no effect without [Night Vision GGA](https://foundryvtt.com/packages/gurps-night-vision) installed and enabled.
```js
/* Usage: /:NightVisionSpell */

console.log(`---------------------- Start NightVisionSpell ----------------------`);
let tokenId = _token.id;
let token = canvas.tokens.get(tokenId); // Get the token object
let actor = token.actor;
if (!actor) {
    ui.notifications.warn(`Token does not have an associated actor.`);
} else {
    console.log(`actor name: ${actor.name}`);
    if (actor.flags.NightVisionSpell && actor.flags.NightVisionSpell > 0) {
        console.log(`Night Vision spell is wearing off! Setting it to 0; actor.flags.NightVisionSpell: ${actor.flags.NightVisionSpell}`);
        await actor.update({"flags.NightVisionSpell": 0});
        console.log(`Night Vision spell has worn off! actor.flags.NightVisionSpell: ${actor.flags.NightVisionSpell}`);
    } else if (actor.flags.NightVisionSpell && actor.flags.NightVisionSpell < 1) {
        console.log(`Night Vision spell is not active!  Setting it to 9; actor.flags.NightVisionSpell: ${actor.flags.NightVisionSpell}`);
        await actor.update({"flags.NightVisionSpell": 9});
        console.log(`Night Vision spell is active! actor.flags.NightVisionSpell: ${actor.flags.NightVisionSpell}`);
    } else {
        console.log(`Night Vision spell is not active. Setting it to 9.`);
        await actor.update({"flags.NightVisionSpell": 9});
        console.log(`Set actor.flags.NightVisionSpell: ${actor.flags.NightVisionSpell}`);
    }    
}

token.release();
token.control();

let refreshOtF = `/remote [/r [/:TokenRefresh]]`; // /remote [/r [/:TokenRefresh]]
await GURPS.executeOTF(refreshOtF);

console.log(`---------------------- End NightVisionSpell ----------------------`);
```

## TokenRefresh
```js
// force token deslect then reselect 
let tokenId = _token.id;
let token = canvas.tokens.get(tokenId); // Get the token object
token.release();
token.control();
```

Copy and paste the above scripts into macros in your game.

## Dark Vision Spell Effect Macro
```js
/* Usage: /:DarkVisionSpell
 *
 */

console.log(`---------------------- Start DarkVisionSpell ----------------------`);
let tokenId = _token.id;
let token = canvas.tokens.get(tokenId); // Get the token object
let actor = token.actor;
let tokenDoc = await token.document; // wake up lazy document

let sightRange = 1000;

if (!actor) {
    ui.notifications.warn(`Token does not have an associated actor.`);
} else {
    console.log(`actor name: ${actor.name}`);
    if (actor.flags.DarkVisionSpell && actor.flags.DarkVisionSpell === true) {
        console.log(`Dark Vision spell is wearing off! Setting it to false; actor.flags.DarkVisionSpell: ${actor.flags.DarkVisionSpell}`);
        await actor.update({"flags.DarkVisionSpell": false});
        await tokenDoc.update({"sight.range": 1, "sight.visionMode": "basic"});
        if (actor.flags.NightVisionSpell && actor.flags.NightVisionSpell > 0) {
            console.log(`Night Vision spell is wearing off! Setting it to 0; actor.flags.NightVisionSpell: ${actor.flags.NightVisionSpell}`);
            await actor.update({"flags.NightVisionSpell": 0});
        }
        console.log(`Dark Vision spell has worn off! actor.flags.DarkVisionSpell: ${actor.flags.DarkVisionSpell}`);
    } else if (actor.flags.DarkVisionSpell && actor.flags.DarkVisionSpell === false) {
        console.log(`Dark Vision spell is not active!  Setting it to true; actor.flags.DarkVisionSpell: ${actor.flags.DarkVisionSpell}`);
        await actor.update({"flags.DarkVisionSpell": true});
        console.log(`Dark Vision has no levels and grants 1000 yards of sight: ${sightRange} `); // 123
        await tokenDoc.update({"sight.range": sightRange, "sight.visionMode": "darkvision"});
        if (actor.flags.NightVisionSpell && actor.flags.NightVisionSpell > 0) {
            console.log(`Night Vision spell is wearing off! Setting it to 0; actor.flags.NightVisionSpell: ${actor.flags.NightVisionSpell}`);
            await actor.update({"flags.NightVisionSpell": 0});
        }
        console.log(`Dark Vision spell is active! actor.flags.DarkVisionSpell: ${actor.flags.DarkVisionSpell}`);
    } else {
        console.log(`Dark Vision spell is not active. Setting it to true.`);
        await actor.update({"flags.DarkVisionSpell": true});
        console.log(`Set actor.flags.DarkVisionSpell: ${actor.flags.DarkVisionSpell}`);
        console.log(`Dark Vision has no levels and grants 1000 yards of sight: ${sightRange} `); // 123
        await tokenDoc.update({"sight.range": sightRange, "sight.visionMode": "darkvision"});
        console.log(`Dark Vision spell is active! actor.flags.DarkVisionSpell: ${actor.flags.DarkVisionSpell}`);
    }    
}

token.release();
token.control();

let refreshOtF = `/remote [/r [/:TokenRefresh]]`; // /remote [/r [/:TokenRefresh]]
await GURPS.executeOTF(refreshOtF);

console.log(`---------------------- End DarkVisionSpell ----------------------`);
```