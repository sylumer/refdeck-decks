---
theme: default
version: 1.0
tags: [http, status-codes, web, reference]
---

# HTTP Status Codes

All the commonly used status codes, organised by class. Click a class chip to filter, click a code for its full meaning.

<div id="httpStatusPreview" class="refdeck-hs-preview" aria-live="polite">
  <div id="hsPreviewCode" class="refdeck-hs-preview-code">?</div>
  <div class="refdeck-hs-preview-text">
    <div id="hsPreviewName" class="refdeck-hs-preview-name">Click a status code</div>
    <div id="hsPreviewDesc" class="refdeck-hs-preview-desc">&nbsp;</div>
  </div>
</div>

<div id="hsLegend" class="refdeck-hs-legend" role="list"></div>
<div id="hsGrid" class="refdeck-hs-grid" role="list"></div>

<style>
.refdeck-hs-preview {
  display: flex;
  align-items: center;
  gap: 1em;
  margin: 0.5em 0 0.75em;
  padding: 0.6em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  min-height: 64px;
}
.refdeck-hs-preview-code {
  width: 64px;
  height: 64px;
  flex-shrink: 0;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.15);
  border: 1px solid rgba(127, 127, 127, 0.25);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.4em;
  font-weight: 700;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
}
.refdeck-hs-preview-text {
  min-width: 0;
  flex: 1;
}
.refdeck-hs-preview-name {
  font-weight: 600;
  font-size: 1.05em;
}
.refdeck-hs-preview-desc {
  font-size: 0.92em;
  opacity: 0.9;
  line-height: 1.35;
  margin-top: 0.2em;
}
.refdeck-hs-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4em;
  margin-bottom: 0.6em;
}
.refdeck-hs-legend-item {
  font-size: 0.85em;
  padding: 0.25em 0.7em;
  border-radius: 999px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.08);
  cursor: pointer;
  color: inherit;
  font-family: inherit;
}
.refdeck-hs-legend-item.refdeck-hs-active {
  background: rgba(59, 130, 246, 0.3);
  border-color: rgba(59, 130, 246, 0.7);
}
.refdeck-hs-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(90px, 1fr));
  gap: 0.4em;
}
.refdeck-hs-cell {
  padding: 0.5em 0.4em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.25);
  background: rgba(127, 127, 127, 0.06);
  cursor: pointer;
  text-align: center;
  color: inherit;
  font-family: inherit;
}
.refdeck-hs-cell:hover,
.refdeck-hs-cell:focus-visible {
  background: rgba(59, 130, 246, 0.2);
  border-color: rgba(59, 130, 246, 0.6);
  outline: none;
}
.refdeck-hs-cell.refdeck-hs-selected {
  background: rgba(59, 130, 246, 0.4);
  border-color: rgba(59, 130, 246, 0.9);
}
.refdeck-hs-cell.refdeck-hs-dim {
  opacity: 0.25;
}
.refdeck-hs-cell-code {
  font-weight: 700;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.95em;
}
.refdeck-hs-cell-name {
  font-size: 0.72em;
  opacity: 0.85;
  line-height: 1.2;
  margin-top: 0.15em;
}
</style>

<script>
(function () {
  var CODES = [
    { code: 100, name: 'Continue', cls: '1xx', desc: 'Client should continue sending the request body; the initial part has been received and not yet rejected.' },
    { code: 101, name: 'Switching Protocols', cls: '1xx', desc: 'Server is switching protocols as requested by an Upgrade header, e.g. to WebSocket.' },
    { code: 200, name: 'OK', cls: '2xx', desc: 'The request succeeded. Meaning of the response body depends on the method (e.g. representation for GET, result of the action for POST).' },
    { code: 201, name: 'Created', cls: '2xx', desc: 'The request succeeded and a new resource was created — typically returned by POST, with a Location header pointing to it.' },
    { code: 202, name: 'Accepted', cls: '2xx', desc: 'The request has been accepted for processing, but processing is not complete — used for async work.' },
    { code: 204, name: 'No Content', cls: '2xx', desc: 'The request succeeded but there is no body to return — common for DELETE or successful PUT.' },
    { code: 206, name: 'Partial Content', cls: '2xx', desc: 'Server is delivering only part of the resource, per a Range header — used for resumable downloads/video seeking.' },
    { code: 301, name: 'Moved Permanently', cls: '3xx', desc: 'The resource has permanently moved to a new URL, given in Location. Clients should update bookmarks/links.' },
    { code: 302, name: 'Found', cls: '3xx', desc: 'The resource temporarily lives at a different URL. Historically often misused for what 303 was meant for.' },
    { code: 303, name: 'See Other', cls: '3xx', desc: 'Redirect the client to a different URL, always via GET — the standard "POST then redirect to a GET result page" response.' },
    { code: 304, name: 'Not Modified', cls: '3xx', desc: 'The cached version is still valid (per ETag/If-Modified-Since); no body is sent, saving bandwidth.' },
    { code: 307, name: 'Temporary Redirect', cls: '3xx', desc: 'Like 302, but guarantees the method and body are NOT changed on the redirected request (unlike 302 in older clients).' },
    { code: 308, name: 'Permanent Redirect', cls: '3xx', desc: 'Like 301, but guarantees the method and body are preserved on the redirected request.' },
    { code: 400, name: 'Bad Request', cls: '4xx', desc: 'The server can\'t process the request due to a client error — malformed syntax, invalid data, etc.' },
    { code: 401, name: 'Unauthorized', cls: '4xx', desc: 'Authentication is required and has failed or not been provided. (Misleadingly named — it really means "unauthenticated".) Sent with a WWW-Authenticate header.' },
    { code: 403, name: 'Forbidden', cls: '4xx', desc: 'The server understood the request but refuses to authorise it — unlike 401, re-authenticating won\'t help.' },
    { code: 404, name: 'Not Found', cls: '4xx', desc: 'The server can\'t find the requested resource. Doesn\'t reveal whether the URL is wrong or the resource simply doesn\'t exist.' },
    { code: 405, name: 'Method Not Allowed', cls: '4xx', desc: 'The HTTP method used isn\'t supported for this resource — e.g. POSTing to a read-only endpoint.' },
    { code: 406, name: 'Not Acceptable', cls: '4xx', desc: 'No representation matching the client\'s Accept headers is available.' },
    { code: 408, name: 'Request Timeout', cls: '4xx', desc: 'The server timed out waiting for the request from the client.' },
    { code: 409, name: 'Conflict', cls: '4xx', desc: 'The request conflicts with the current state of the resource — e.g. an edit conflict or duplicate creation.' },
    { code: 410, name: 'Gone', cls: '4xx', desc: 'The resource is permanently gone and no forwarding address is known — stronger and more deliberate than 404.' },
    { code: 411, name: 'Length Required', cls: '4xx', desc: 'The request needs a Content-Length header that wasn\'t supplied.' },
    { code: 413, name: 'Content Too Large', cls: '4xx', desc: 'The request body is larger than the server is willing/able to process.' },
    { code: 414, name: 'URI Too Long', cls: '4xx', desc: 'The requested URL is longer than the server can interpret.' },
    { code: 415, name: 'Unsupported Media Type', cls: '4xx', desc: 'The request body\'s media type isn\'t supported by the server/endpoint.' },
    { code: 418, name: "I'm a Teapot", cls: '4xx', desc: 'An April Fools\' RFC joke (RFC 2324, HTCPCP) — a server refuses to brew coffee because it is a teapot. Not meant for real use, but many frameworks implement it anyway.' },
    { code: 422, name: 'Unprocessable Content', cls: '4xx', desc: 'The request is well-formed but semantically invalid — e.g. failed validation on an otherwise valid JSON body.' },
    { code: 429, name: 'Too Many Requests', cls: '4xx', desc: 'The client has sent too many requests in a given time (rate limiting). Often paired with a Retry-After header.' },
    { code: 500, name: 'Internal Server Error', cls: '5xx', desc: 'A generic catch-all for an unexpected server-side error, with no more specific code applicable.' },
    { code: 501, name: 'Not Implemented', cls: '5xx', desc: 'The server doesn\'t support the functionality required to fulfil the request (e.g. an unrecognised method).' },
    { code: 502, name: 'Bad Gateway', cls: '5xx', desc: 'A server acting as a gateway/proxy got an invalid response from the upstream server.' },
    { code: 503, name: 'Service Unavailable', cls: '5xx', desc: 'The server isn\'t ready to handle the request — overloaded or down for maintenance. Often paired with Retry-After.' },
    { code: 504, name: 'Gateway Timeout', cls: '5xx', desc: 'A server acting as a gateway/proxy didn\'t get a timely response from the upstream server.' },
    { code: 505, name: 'HTTP Version Not Supported', cls: '5xx', desc: 'The server doesn\'t support the HTTP protocol version used in the request.' }
  ];

  var CLASSES = {
    '1xx': { label: '1xx Informational', color: 'rgba(148, 163, 184, 0.35)' },
    '2xx': { label: '2xx Success', color: 'rgba(34, 197, 94, 0.35)' },
    '3xx': { label: '3xx Redirection', color: 'rgba(59, 130, 246, 0.35)' },
    '4xx': { label: '4xx Client Error', color: 'rgba(234, 179, 8, 0.35)' },
    '5xx': { label: '5xx Server Error', color: 'rgba(239, 68, 68, 0.35)' }
  };

  var grid = document.getElementById('hsGrid');
  var legend = document.getElementById('hsLegend');
  var previewCode = document.getElementById('hsPreviewCode');
  var previewName = document.getElementById('hsPreviewName');
  var previewDesc = document.getElementById('hsPreviewDesc');
  if (!grid) return;

  var activeFilter = null;

  CODES.forEach(function (entry) {
    var cell = document.createElement('button');
    cell.type = 'button';
    cell.className = 'refdeck-hs-cell';
    cell.dataset.cls = entry.cls;
    cell.style.background = CLASSES[entry.cls].color.replace('0.35', '0.12');
    cell.innerHTML = '<div class="refdeck-hs-cell-code">' + entry.code + '</div>' +
      '<div class="refdeck-hs-cell-name">' + entry.name + '</div>';
    cell.addEventListener('click', function () {
      document.querySelectorAll('.refdeck-hs-cell').forEach(function (c) {
        c.classList.remove('refdeck-hs-selected');
      });
      cell.classList.add('refdeck-hs-selected');
      previewCode.textContent = entry.code;
      previewName.textContent = entry.name;
      previewDesc.textContent = entry.desc;
      previewCode.style.background = CLASSES[entry.cls].color.replace('0.35', '0.3');
      previewCode.style.borderColor = CLASSES[entry.cls].color.replace('0.35', '0.9');
    });
    grid.appendChild(cell);
  });

  Object.keys(CLASSES).forEach(function (cls) {
    var chip = document.createElement('button');
    chip.type = 'button';
    chip.className = 'refdeck-hs-legend-item';
    chip.textContent = CLASSES[cls].label;
    chip.addEventListener('click', function () {
      if (activeFilter === cls) {
        activeFilter = null;
        chip.classList.remove('refdeck-hs-active');
      } else {
        activeFilter = cls;
        document.querySelectorAll('.refdeck-hs-legend-item').forEach(function (c) {
          c.classList.remove('refdeck-hs-active');
        });
        chip.classList.add('refdeck-hs-active');
      }
      document.querySelectorAll('.refdeck-hs-cell').forEach(function (c) {
        c.classList.toggle('refdeck-hs-dim', activeFilter !== null && c.dataset.cls !== activeFilter);
      });
    });
    legend.appendChild(chip);
  });
})();
</script>

## 1xx — Informational

Rarely seen directly by application code; handled by the HTTP layer itself.

| Code | Name                | Meaning                                             |
| :--- | :------------------ | :-------------------------------------------------- |
| 100  | Continue            | Client should proceed to send the request body      |
| 101  | Switching Protocols | Server agrees to switch protocol, e.g. to WebSocket |

## 2xx — Success

| Code | Name            | Meaning                                         |
| :--- | :-------------- | :---------------------------------------------- |
| 200  | OK              | Standard success response                       |
| 201  | Created         | A new resource was created                      |
| 202  | Accepted        | Accepted for async processing, not yet complete |
| 204  | No Content      | Success, no response body                       |
| 206  | Partial Content | Range request fulfilled partially               |

## 3xx — Redirection

| Code | Name               | Meaning                                                               |
| :--- | :----------------- | :-------------------------------------------------------------------- |
| 301  | Moved Permanently  | Resource permanently at a new URL                                     |
| 302  | Found              | Temporary redirect (historically ambiguous about method preservation) |
| 303  | See Other          | Redirect via GET regardless of original method                        |
| 304  | Not Modified       | Cached copy is still valid                                            |
| 307  | Temporary Redirect | Temporary; method/body preserved                                      |
| 308  | Permanent Redirect | Permanent; method/body preserved                                      |

## 4xx — Client Error

| Code | Name                   | Meaning                               |
| :--- | :--------------------- | :------------------------------------ |
| 400  | Bad Request            | Malformed request                     |
| 401  | Unauthorized           | Not authenticated                     |
| 403  | Forbidden              | Authenticated, but not permitted      |
| 404  | Not Found              | Resource doesn't exist (or hidden)    |
| 405  | Method Not Allowed     | Wrong HTTP method for this resource   |
| 409  | Conflict               | Conflicts with current resource state |
| 410  | Gone                   | Permanently removed, deliberately     |
| 415  | Unsupported Media Type | Body's content-type not supported     |
| 422  | Unprocessable Content  | Well-formed but semantically invalid  |
| 429  | Too Many Requests      | Rate limited                          |

## 5xx — Server Error

| Code | Name                  | Meaning                                   |
| :--- | :-------------------- | :---------------------------------------- |
| 500  | Internal Server Error | Generic server-side failure               |
| 502  | Bad Gateway           | Upstream server gave an invalid response  |
| 503  | Service Unavailable   | Server overloaded or down for maintenance |
| 504  | Gateway Timeout       | Upstream server didn't respond in time    |

## 401 vs 403 Clarification

**401 Unauthorized** actually means *unauthenticated* — you haven't proven who you are (or your credentials were rejected).

**403 Forbidden** means the server knows who you are and you're simply not allowed — logging in again won't help.
