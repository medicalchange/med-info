---
last_updated: 2026-11-12
layout: links-page
title: Active Drug Shortages (Canada)
kicker: Medication availability
description: Filtered nightly snapshot from Health Product Shortages Canada.
back_url: /
back_label: Back to all resources
permalink: /shortages/
---

<p>This snapshot includes active shortage reports with a reported estimated end date; reports without one are excluded. Estimated dates may change and do not guarantee local stock. The reported strength values below are condensed product information, not prescribed doses; combination ingredients and concentration denominators may not be preserved. Products are grouped by name across manufacturers and strengths; the displayed end date is the earliest estimate in each group and may already have passed. It does not mean every product in the group will be available on that date. Check the original report and product information before identifying or prescribing a product. Use <a href="https://www.canada.ca/en/health-canada/services/drugs-health-products/drug-products/drug-shortages/information-health-care-providers.html">Health Canada’s guidance on finding current shortage reports</a> and consult your pharmacy about local availability.</p>

<p id="shortage-refresh-ts"><strong>Last refreshed:</strong> loading...</p>
<label for="shortage-search"><strong>Search drugs:</strong></label>
<input id="shortage-search" type="text" placeholder="Type a drug name" />
<div id="drug-shortage-widget" aria-live="polite"></div>

<details class="input-details">
  <summary>New additions and refresh history</summary>
  <div class="input-details-body">
    <div id="shortage-new-widget"></div>
    <div id="shortage-history-widget"></div>
  </div>
</details>

<script>
document.addEventListener("DOMContentLoaded", async function () {
  const mount = document.getElementById("drug-shortage-widget");
  const newMount = document.getElementById("shortage-new-widget");
  const historyMount = document.getElementById("shortage-history-widget");
  const searchInput = document.getElementById("shortage-search");
  const tsEl = document.getElementById("shortage-refresh-ts");
  if (!mount || !newMount || !historyMount || !searchInput) return;

  const staticSnapshotUrl = "https://raw.githubusercontent.com/medicalchange/drug-shortage-feed/main/data/condensed-shortages.json";
  let allItems = [];

  function fmtDate(value) {
    if (!value) return "n/a";
    const d = new Date(value);
    return Number.isNaN(d.getTime()) ? "n/a" : d.toLocaleDateString();
  }

  function fmtTimestamp(value) {
    if (!value) return "n/a";
    const d = new Date(value);
    return Number.isNaN(d.getTime()) ? "n/a" : d.toLocaleString();
  }

  function esc(text) {
    return String(text || "")
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;")
      .replace(/\"/g, "&quot;")
      .replace(/'/g, "&#039;");
  }

  function renderRows(items) {
    return items
      .map((entry) => {
        const doseText = Array.isArray(entry.doses) && entry.doses.length ? entry.doses.join(', ') : 'n/a';
        const etaText = fmtDate(entry.expectedBackInStockDate);
        const drug = entry.drug || "Unnamed product";
        return `<li><strong>${esc(drug)}</strong> | Reported strength values: ${esc(doseText)} | Estimated end: ${esc(etaText)}</li>`;
      })
      .join('');
  }

  function renderMainList(items) {
    const rows = renderRows(items);
    if (!rows) {
      mount.innerHTML = '<p>No matching shortages in this filtered snapshot.</p>';
      return;
    }
    mount.innerHTML = `<h3>Shortages with an estimated end date (${items.length})</h3><ul>${rows}</ul>`;
  }

  function renderHistory(history) {
    if (!Array.isArray(history) || history.length === 0) {
      historyMount.innerHTML = '<h3>Recent Additions History (Last 14 Refreshes)</h3><p>No history available yet.</p>';
      return;
    }

    const withAdditions = history
      .filter((entry) => Number(entry.addedDrugsCount || 0) > 0)
      .slice(0, 14);

    if (withAdditions.length === 0) {
      historyMount.innerHTML = '<h3>Recent Additions History (Last 14 Refreshes)</h3><p>No refreshes with additions yet.</p>';
      return;
    }

    const rows = withAdditions.map((entry) => {
      const dateLabel = fmtTimestamp(entry.refreshedAt);
      const addedCount = Number(entry.addedDrugsCount || 0);
      const names = Array.isArray(entry.addedDrugs)
        ? entry.addedDrugs.map((d) => d.drug).filter(Boolean).join(', ')
        : '';
      const namesLabel = names
        ? `<div style="margin-top:4px;white-space:normal;word-break:break-word;"><strong>Drugs:</strong> ${esc(names)}</div>`
        : '';
      return `<li><strong>${esc(dateLabel)}</strong> | Added: ${addedCount}${namesLabel}</li>`;
    }).join('');

    historyMount.innerHTML = `<h3>Recent Additions History (Last 14 Refreshes)</h3><ul>${rows}</ul>`;
  }

  async function fetchJson(url) {
    const response = await fetch(url, { cache: 'no-store' });
    if (!response.ok) throw new Error(`Request failed (${response.status})`);
    return response.json();
  }

  mount.innerHTML = '<p>Loading shortages...</p>';
  newMount.innerHTML = '<p>Loading new additions...</p>';
  historyMount.innerHTML = '<p>Loading refresh history...</p>';

  try {
    const payload = await fetchJson(staticSnapshotUrl);
    allItems = Array.isArray(payload.results) ? payload.results : [];
    const added = Array.isArray(payload.addedDrugs) ? payload.addedDrugs : [];
    const history = Array.isArray(payload.addedHistory) ? payload.addedHistory : [];

    if (tsEl) {
      const refreshedAt = payload.refreshedAt ? fmtTimestamp(payload.refreshedAt) : "n/a";
      tsEl.innerHTML = `<strong>Last refreshed:</strong> ${esc(refreshedAt)}`;
    }

    const addedRows = renderRows(added);
    if (addedRows) {
      newMount.innerHTML = `
        <h3>New Since Last Refresh (${added.length})</h3>
        <ul>${addedRows}</ul>
      `;
    } else {
      newMount.innerHTML = '<h3>New Since Last Refresh</h3><p>No newly added drugs since the previous refresh.</p>';
    }

    renderHistory(history);
    renderMainList(allItems);

    searchInput.addEventListener('input', function () {
      const query = String(searchInput.value || '').trim().toLowerCase();
      if (!query) {
        renderMainList(allItems);
        return;
      }

      const filtered = allItems.filter((entry) => {
        const drug = String(entry.drug || '').toLowerCase();
        const doses = Array.isArray(entry.doses) ? entry.doses.join(' ').toLowerCase() : '';
        return drug.includes(query) || doses.includes(query);
      });
      renderMainList(filtered);
    });
  } catch (error) {
    newMount.innerHTML = '';
    historyMount.innerHTML = '';
    mount.innerHTML = `<p>Failed to load shortages: ${esc(error.message)}</p>`;
  }
});
</script>

