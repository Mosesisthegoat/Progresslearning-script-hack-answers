# Progresslearning-script-hack-answers
Progress learning awsnwers for chrome install tamper monkey/voilent monkey
// ==UserScript==
// @name         Progress Learning Answer Highlighter (Fixed ID)
// @namespace    ollie.bench
// @version      1.4
// @description  Blue highlight + checkmark — works with Practice Questions format
// @author       olliE
// @match        https://app.progresslearning.com/*
// @match        https://items.learnosity.com/*
// @match        https://*.learnosity.com/*
// @run-at       document-start
// @grant        GM_getValue
// @grant        GM_setValue
// @grant        GM_setClipboard
// @grant        unsafeWindow
// ==/UserScript==

(function () {
  "use strict";

  const log = (...a) => console.log("%c[ProgressHack]", "color:#0f0", ...a);

  // ---------- Store answers under multiple possible keys ----------
  function storeItems(json) {
    try {
      const templateId = json?.data?.request?.activity_template_id;
      const items = json?.data?.apiActivity?.items;
      if (!templateId || !items) return;

      // Store under the official template id
      GM_setValue(templateId, items);
      GM_setValue("last_items", items);           // always keep the latest
      GM_setValue("last_template_id", templateId);

      log("Stored", items.length, "items under", templateId);
    } catch (e) {}
  }

  // XHR hook
  const OriginalXHR = unsafeWindow.XMLHttpRequest;
  unsafeWindow.XMLHttpRequest = class extends OriginalXHR {
    constructor(...args) {
      super(...args);
      this.addEventListener("load", () => {
        try { storeItems(JSON.parse(this.responseText)); } catch {}
      });
    }
  };

  // fetch hook
  const originalFetch = unsafeWindow.fetch;
  unsafeWindow.fetch = async function (...args) {
    const res = await originalFetch.apply(this, args);
    try {
      const json = await res.clone().json();
      storeItems(json);
    } catch {}
    return res;
  };

  if (location.host !== "app.progresslearning.com") return;

  // ---------- Better ID detection ----------
  function findPossibleIds() {
    const ids = [];
    for (const part of location.pathname.split("/")) {
      try {
        const decoded = atob(part);
        if (decoded && decoded.length > 5) {
          ids.push(decoded);
        }
      } catch {}
    }
    // Also add the last known template id
    const last = GM_getValue("last_template_id", null);
    if (last) ids.push(last);
    return ids;
  }

  function getAnswers() {
    // 1. Try last known items first (most reliable)
    let items = GM_getValue("last_items", null);
    if (items?.length) return items;

    // 2. Try every decoded path segment
    const possibleIds = findPossibleIds();
    for (const id of possibleIds) {
      items = GM_getValue(id, null);
      if (items?.length) {
        log("Found answers under", id);
        return items;
      }
    }
    return null;
  }

  // ---------- Highlight ----------
  function highlight() {
    const items = getAnswers();
    if (!items?.length) return;

    const visible = [...document.querySelectorAll(".lrn-assess-item, .lrn-item, [data-reference]")].find(el => {
      const style = el.getAttribute("style") || "";
      const rect = el.getBoundingClientRect();
      return (style.includes("visibility: visible") || rect.height > 50) && el.offsetParent !== null;
    });

    if (!visible) return;

    const ref = visible.getAttribute("data-reference") || visible.dataset.reference;
    if (!ref) return;

    const answerCard = items.find(a => a.reference === ref);
    if (!answerCard?.questions?.[0]) return;

    const question = answerCard.questions[0];

    if (question.type === "mcq") {
      const correct = question.validation?.valid_response?.value?.[0];
      if (correct === undefined) return;

      const options = [...visible.querySelectorAll(".lrn-possible-answer, .lrn-mcq-option, [class*='possible-answer']")];

      options.forEach(opt => {
        const oldMark = opt.querySelector(".ollie-check");
        if (oldMark) oldMark.remove();
        opt.style.outline = "";
        opt.style.backgroundColor = "";
        opt.style.opacity = "";

        const letterEl = opt.querySelector(".lrn-label, .lrn-possible-answer-label, span");
        const letter = (letterEl || opt).innerText.trim().toUpperCase()[0];
        const isCorrect = letter === String(correct).toUpperCase() ||
                          opt.innerText.trim().toUpperCase().startsWith(String(correct).toUpperCase());

        if (isCorrect) {
          opt.style.outline = "3px solid #0a84ff";
          opt.style.backgroundColor = "rgba(10, 132, 255, 0.15)";
          opt.style.borderRadius = "8px";

          const check = document.createElement("span");
          check.className = "ollie-check";
          check.textContent = " ✓";
          check.style.cssText = "color:#0a84ff;font-weight:900;font-size:18px;margin-left:8px;";
          (opt.querySelector("div") || opt).appendChild(check);
        } else {
          opt.style.opacity = "0.55";
        }
      });
    }
  }

  setInterval(highlight, 250);

  document.addEventListener("keyup", (e) => {
    if (e.key === "Enter") {
      const next = document.querySelector("#lrn_assess_next_btn, .lrn-next-btn, button[aria-label*='Next']");
      if (next) next.click();
    }
  });

  // Better dump
  unsafeWindow.dumpProgressAnswers = () => {
    const data = {
      possibleIds: findPossibleIds(),
      lastTemplateId: GM_getValue("last_template_id", null),
      lastItemsCount: GM_getValue("last_items", null)?.length || 0,
      url: location.href
    };
    console.log(data);
    GM_setClipboard(JSON.stringify(data, null, 2));
    alert("Debug info copied + printed to console");
  };

  log("Fixed ID version loaded — waiting for answers...");
})();
