# files.host API v1

Use the configured application origin for API calls. The public content URL in a successful response points to a different, cookieless origin. All API changes use POST. All JSON inputs are objects. Sensitive fields belong in the authorization header or body. Upload one file per multipart request. Responses carry an HTTP status and an envelope containing `status`, `error`, `message`, `data`, a request ID and a stable error code on failures. Keep private requests and receipts out of diagnostic logs.

## Prepare an operation

Generate three independent random values, a 32-byte operation-owner capability (owner), a 16-byte operation identifier and a 32-byte deletion secret before requesting a grant. Encode identifiers and hashes as lowercase hexadecimal. The verifier is the SHA-256 of the **32 original secret bytes**. The file hash is SHA-256 over the exact original file, including BOMs or zero bytes. The server never needs the plaintext deletion secret to publish or reconcile a file.

| Path under /api/v1 | Request | Success |
| --- | --- | --- |
| /access | JSON `{}`. Optional bearer verifies a shared code. | `stage,state,max_bytes,remaining_bytes,remaining_files` for the observed public IP |
| /grants | JSON `owner,operation,filename,size,sha256,verifier`. Ordinary callers send the shared code as bearer in closed beta and omit authorization in open beta. Approved servers send their app key as bearer and include `beta_code` in the JSON during closed beta. | `grant,operation,remaining_bytes,max_bytes` |
| /upload | Bearer grant. Multipart fields `operation` and `file`. | `id,url,filename,size,sha256,type,created_at,expires_at,hard_expires_at,tier` |
| /result | Bearer grant. JSON `operation`. | Original published result |
| /delete | JSON `id,secret`. Present the private deletion secret as 64 lowercase hex digits. | Generic acknowledgment |
| /report | JSON `id,reason,details`; optional `contact,urgent`. Supply a short explanation and a safe contact address. | Private acknowledgment reference |

Keep owner private across retries. The operation is scoped to that capability. The server stores its keyed hash. A shared public IP authorizes quota accounting only. Reuse the same operation, filename, size, verified digest and deletion verifier for every retry. A replacement grant has the same authority only for that manifest and subject. A retry can return the prior result. A changed manifest conflicts. Each grant permits one publication for at most five minutes. The 24-hour result window starts with the initial operation. The issuer and application must still be enabled. An expired grant cannot publish a new file.

After a timeout or cancellation keep the operation, secret and grant in memory. Query /result. Pending means a result has not been observed. A request already admitted could still complete. Retry the same manifest when needed. Copy the public URL separately from the private receipt and export a receipt only at the user's request.

Invalid fields, credentials, origins, missing records, conflicting operations, oversized bodies and exhausted quotas return 400, 401, 403, 404, 409, 413 and 429 respectively. Honor Retry-After when provided. Treat a timeout or 5xx during upload as ambiguous. Browser preflight uses OPTIONS. Ordinary uploads support credentialless CORS from any origin, including opaque origins. App-scoped grant consumption uses the app’s configured origins. Staff endpoints require the application origin. Capacity pauses return 503. A paused read leaves retention unchanged. Staff sessions and CSRF belong on the application origin only.

Send exactly two multipart parts, `operation` and `file`. Extra/repeated fields are rejected. Applications can hand off to the public workspace through its **Use a grant from an approved app** control. Only with explicit user approval, export a private JSON object containing `grant,operation,filename,size,sha256,verifier,secret`. The user imports it and selects the matching file. Treat this file as a credential and deletion receipt. Keep it out of URLs and logs.

## Clients

The PHP CLI example generates the verifier and uploads the original file using `CURLFile`. Precreate a private receipt destination or use a shell with private creation permissions.

```sh
umask 077
php examples/upload.php ./sample.txt > ./private-receipt.json
```

For curl grant issuance, save the prepared JSON manifest (including owner and verifier) to a private file. During closed beta, put a single Authorization bearer header containing the shared code in PRIVATE_HEADERS. During open beta leave that file empty. Extract the returned grant into a private file.

```sh
umask 077
curl --silent --show-error --fail-with-body --header @"$PRIVATE_HEADERS" \
  --header 'Content-Type: application/json' --data-binary @"$PRIVATE_MANIFEST" \
  "$APP_ORIGIN/api/v1/grants" | jq -er '.data.grant' > "$PRIVATE_GRANT_FILE"
```

For direct curl multipart use a grant and operation already issued for these exact bytes. Read the private grant from a protected file into the header stream. Keep shell tracing disabled.

```sh
{ printf 'Authorization: Bearer '; tr -d '\r\n' < "$PRIVATE_GRANT_FILE"; printf '\n'; } |
  curl --silent --show-error --fail-with-body --header @- \
    --form-string "operation=$OPERATION" --form "file=@./sample.txt" "$APP_ORIGIN/api/v1/upload"
curl --silent --show-error --head "$PUBLIC_FILE_URL"
```

Import the SDK in stream.HTML or the stream.FGC/Wails frontend. Set an absolute HTTPS application origin, including in downloaded copies. Use localhost HTTP for development if the browser restricts file URLs. Read `stage` and `remaining_bytes` before prompting for the shared code. The same IP shares 32 MiB across all sources per rolling 24 hours. Changing networks can change the allowance.

```js
const access = await allowance(config.appOrigin, signal);
const code = access.stage === 'closed' ? betaCodeInput.value.trim() : '';
const prepared = await prepareUpload(file);
const grant = await issueGrant(config.appOrigin, prepared, code, signal);
const receipt = await upload(config.appOrigin, file, prepared, grant, signal);
// After an ambiguous response, reconcile(config.appOrigin, prepared, grant).
```

For PHP set FILES_HOST_ORIGIN and, during closed beta, FILES_HOST_BETA_CODE. Only a trusted app server should set FILES_HOST_APP_KEY. Its default quota IP is its connection address. A proxy explicitly listed under TRUSTED_PROXIES can overwrite X-Real-IP with the verified client address. Grant consumption must come from that IP. A JSON client_ip, app_id, Origin or referrer conveys no additional authority. Keep private operations and grants out of URLs and logs. A distributed app needs no long-lived key.

## Direct reads

GET or HEAD the returned URL. Successful GET, HEAD, single byte-range 206 and ETag 304 requests reaching the service refresh idle expiry within the hard deadline. OPTIONS, invalid ranges, errors and private staff previews do not. Range support is for a single byte range. Public responses require private cache revalidation. OBS visibility alone does not generate requests. Keep an offline copy when expiry or storage failure would interrupt a production.
