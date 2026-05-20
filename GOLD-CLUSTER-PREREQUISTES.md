<h1 data-section-id="c20jqb" data-start="0" data-end="49">GitHub Wiki Page – Gold Cluster Migration Guide</h1>
<h2 data-section-id="rzkdgm" data-start="51" data-end="62">Overview</h2>
<p data-start="64" data-end="386">This wiki page documents the migration of the <strong data-start="110" data-end="139">Common Notify (nr-notify)</strong> application from the BC Government OpenShift <strong data-start="185" data-end="195">Silver</strong> cluster to the <strong data-start="211" data-end="219">Gold</strong> cluster. It includes prerequisites, required configuration updates, deployment steps, testing procedures, and rollback guidance. </p>
<hr data-start="388" data-end="391">
<h1 data-section-id="rkx5t3" data-start="393" data-end="439">Common Notify – Gold Cluster Migration Guide</h1>
<h2 data-section-id="3m8bng" data-start="441" data-end="463">Project Information</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Item | Value
-- | --
Project | Common Notify (nr-notify)
Current Cluster | Silver (Kamloops)
Target Cluster | Gold (Kamloops + Calgary DR)
Migration Type | OpenShift Cluster Migration
Environment Scope | DEV / TEST / PROD

</div></div>
<hr data-start="1554" data-end="1557">
<h1 data-section-id="1pna4kj" data-start="1559" data-end="1574">Prerequisites</h1>
<h2 data-section-id="1kmae6l" data-start="1576" data-end="1598">Access Requirements</h2>
<p data-start="1600" data-end="1636">Request Gold cluster access through:</p>
<ul data-start="1638" data-end="1733">
<li data-section-id="1rdxjeh" data-start="1638" data-end="1670">
<a data-start="1640" data-end="1670" class="decorated-link cursor-pointer" rel="noopener">PlatformServicesTeam@gov.bc.ca</a>
</li>
<li data-section-id="1xtcw2x" data-start="1671" data-end="1698">
Platform Product Registry
</li>
<li data-section-id="qrx90y" data-start="1699" data-end="1733">
Product owner onboarding process
</li>
</ul>
<h2 data-section-id="1m6txw5" data-start="1735" data-end="1748">Namespaces</h2>
<p data-start="1750" data-end="1785">New namespaces will be provisioned:</p>
<pre class="overflow-visible! px-0!" data-start="1787" data-end="1882"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>&lt;license-plate&gt;-dev</span><br><span>&lt;license-plate&gt;-test</span><br><span>&lt;license-plate&gt;-prod</span><br><span>&lt;license-plate&gt;-tools</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="d61hpl" data-start="1884" data-end="1903">Required Secrets</h2>
<p data-start="1905" data-end="1925">Migrate or recreate:</p>
<ul data-start="1927" data-end="2058">
<li data-section-id="14dmmc4" data-start="1927" data-end="1966">
GitHub Actions service account tokens
</li>
<li data-section-id="1464y8" data-start="1967" data-end="1992">
API Gateway credentials
</li>
<li data-section-id="aht9u0" data-start="1993" data-end="2011">
Database secrets
</li>
<li data-section-id="1sgoahj" data-start="2012" data-end="2033">
Application secrets
</li>
<li data-section-id="em0tdx" data-start="2034" data-end="2058">
Keycloak configuration
</li>
</ul>
<hr data-start="2060" data-end="2063">
<h1 data-section-id="101rv8q" data-start="2065" data-end="2097">Required Configuration Changes</h1>
<h1 data-section-id="1rr0g1d" data-start="2099" data-end="2118">1. GitHub Actions</h1>
<h2 data-section-id="x8ti4w" data-start="2120" data-end="2128">Files</h2>
<pre class="overflow-visible! px-0!" data-start="2130" data-end="2262"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>.github/workflows/merge.yml</span><br><span>.github/workflows/pr-open.yml</span><br><span>.github/workflows/pr-close.yml</span><br><span>.github/workflows/.deployer.yml</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="139jicd" data-start="2264" data-end="2290">Update Cluster Endpoint</h2>
<h3 data-section-id="f7535r" data-start="2292" data-end="2302">Before</h3>
<pre class="overflow-visible! px-0!" data-start="2304" data-end="2394"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>oc_server: https://api.silver.devops.gov.bc.ca:6443</span><br><span>oc_namespace: f6bc3f-tools</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-section-id="70fmzm" data-start="2396" data-end="2405">After</h3>
<pre class="overflow-visible! px-0!" data-start="2407" data-end="2508"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>oc_server: https://api.gold.devops.gov.bc.ca:6443</span><br><span>oc_namespace: &lt;new-license-plate&gt;-tools</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="12fmrg2" data-start="2510" data-end="2541">Replace Namespace References</h2>
<pre class="overflow-visible! px-0!" data-start="2543" data-end="2718"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>f6bc3f-dev    → &lt;new-license-plate&gt;-dev</span><br><span>f6bc3f-test   → &lt;new-license-plate&gt;-test</span><br><span>f6bc3f-prod   → &lt;new-license-plate&gt;-prod</span><br><span>f6bc3f-tools  → &lt;new-license-plate&gt;-tools</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="2720" data-end="2723">
<h1 data-section-id="cfxidm" data-start="2725" data-end="2755">2. API Gateway Configuration</h1>
<h2 data-section-id="x8ti4w" data-start="2757" data-end="2765">Files</h2>
<pre class="overflow-visible! px-0!" data-start="2767" data-end="2887"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>api-gateway/config/dev.env</span><br><span>api-gateway/config/test.env</span><br><span>api-gateway/config/prod.env</span><br><span>api-gateway/config/pr.env</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="1c54mul" data-start="2889" data-end="2899">Example</h2>
<h3 data-section-id="f7535r" data-start="2901" data-end="2911">Before</h3>
<pre class="overflow-visible! px-0!" data-start="2913" data-end="2992"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">BACKEND_HOST</span><span class="ͼg">=</span><span>common-notify-dev-backend.f6bc3f-dev.svc.cluster.local</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-section-id="70fmzm" data-start="2994" data-end="3003">After</h3>
<pre class="overflow-visible! px-0!" data-start="3005" data-end="3097"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼm">BACKEND_HOST</span><span class="ͼg">=</span><span>common-notify-dev-backend.&lt;new-license-plate&gt;-dev.svc.cluster.local</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="3099" data-end="3102">
<h1 data-section-id="1p0wah" data-start="3104" data-end="3127">3. Helm Chart Updates</h1>
<h2 data-section-id="1xvw3k3" data-start="3129" data-end="3136">File</h2>
<pre class="overflow-visible! px-0!" data-start="3138" data-end="3172"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>charts/app/values.yaml</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="161waa1" data-start="3174" data-end="3184">Replace</h2>
<pre class="overflow-visible! px-0!" data-start="3186" data-end="3226"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>apps.silver.devops.gov.bc.ca</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3228" data-end="3233">With:</p>
<pre class="overflow-visible! px-0!" data-start="3235" data-end="3273"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>apps.gold.devops.gov.bc.ca</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="3275" data-end="3329">Also remove any hardcoded Silver namespace references.</p>
<hr data-start="3331" data-end="3334">
<h1 data-section-id="1yhjrux" data-start="3336" data-end="3363">4. Database Configuration</h1>
<h2 data-section-id="15w4iky" data-start="3365" data-end="3374">Verify</h2>
<ul data-start="3376" data-end="3468">
<li data-section-id="1dpitnq" data-start="3376" data-end="3410">
Crunchy PostgreSQL configuration
</li>
<li data-section-id="1s6uoqn" data-start="3411" data-end="3427">
Backup storage
</li>
<li data-section-id="1v90iig" data-start="3428" data-end="3448">
Connection strings
</li>
<li data-section-id="loq925" data-start="3449" data-end="3468">
PVC configuration
</li>
</ul>
<hr data-start="3470" data-end="3473">
<h1 data-section-id="zjfco4" data-start="3475" data-end="3499">5. Redis Configuration</h1>
<p data-start="3501" data-end="3510">Validate:</p>
<ul data-start="3512" data-end="3581">
<li data-section-id="1q6jo1k" data-start="3512" data-end="3530">
Redis deployment
</li>
<li data-section-id="iiwttb" data-start="3531" data-end="3558">
Persistence configuration
</li>
<li data-section-id="1igy168" data-start="3559" data-end="3581">
Service connectivity
</li>
</ul>
<hr data-start="3583" data-end="3586">
<h1 data-section-id="1d5037a" data-start="3588" data-end="3606">Migration Phases</h1>
<h1 data-section-id="wvum5y" data-start="3608" data-end="3628">Phase 1 – Planning</h1>
<ul data-start="3630" data-end="3735">
<li data-section-id="qm4w71" data-start="3630" data-end="3651">
Request Gold access
</li>
<li data-section-id="1xi22gs" data-start="3652" data-end="3681">
Audit current configuration
</li>
<li data-section-id="17e1jzi" data-start="3682" data-end="3705">
Document dependencies
</li>
<li data-section-id="196ahb5" data-start="3706" data-end="3735">
Prepare migration checklist
</li>
</ul>
<hr data-start="3737" data-end="3740">
<h1 data-section-id="1jvwksl" data-start="3742" data-end="3772">Phase 2 – Gold Cluster Setup</h1>
<h2 data-section-id="xfo0ee" data-start="3774" data-end="3782">Login</h2>
<pre class="overflow-visible! px-0!" data-start="3784" data-end="3868"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>oc login </span><span class="ͼn">--token</span><span class="ͼg">=</span><span>&lt;token&gt; </span><span class="ͼn">--server</span><span class="ͼg">=</span><span>https://api.gold.devops.gov.bc.ca:6443</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="bgx7lh" data-start="3870" data-end="3910">Create GitHub Actions Service Account</h2>
<pre class="overflow-visible! px-0!" data-start="3912" data-end="3988"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>oc create serviceaccount github-actions </span><span class="ͼn">-n</span><span> &lt;license-plate&gt;-tools</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="1mjro6r" data-start="3990" data-end="4010">Grant Permissions</h2>
<pre class="overflow-visible! px-0!" data-start="4012" data-end="4142"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>oc policy add-role-to-user admin \</span><br><span>system:serviceaccount:&lt;license-plate&gt;-tools:github-actions \</span><br><span class="ͼn">-n</span><span> &lt;license-plate&gt;-dev</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<p data-start="4144" data-end="4169">Repeat for test and prod.</p>
<hr data-start="4171" data-end="4174">
<h1 data-section-id="1heo4vn" data-start="4176" data-end="4204">Phase 3 – Codebase Updates</h1>
<h2 data-section-id="qeuujl" data-start="4206" data-end="4230">Create Feature Branch</h2>
<pre class="overflow-visible! px-0!" data-start="4232" data-end="4288"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">git</span><span> checkout </span><span class="ͼn">-b</span><span> feat/migrate-to-gold-cluster</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="t53k80" data-start="4290" data-end="4319">Search Existing References</h2>
<pre class="overflow-visible! px-0!" data-start="4321" data-end="4387"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">grep</span><span> </span><span class="ͼn">-r</span><span> </span><span class="ͼk">"f6bc3f"</span><span> .</span><br><span class="ͼl">grep</span><span> </span><span class="ͼn">-r</span><span> </span><span class="ͼk">"silver.devops.gov.bc.ca"</span><span> .</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="l52kn7" data-start="4389" data-end="4400">Validate</h2>
<pre class="overflow-visible! px-0!" data-start="4402" data-end="4481"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>yamllint .github/workflows/*.yml</span><br><span>helm template charts/app </span><span class="ͼn">--dry-run</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4483" data-end="4486">
<h1 data-section-id="fn1qyo" data-start="4488" data-end="4514">Phase 4 – DEV Deployment</h1>
<h2 data-section-id="15w4iky" data-start="4516" data-end="4525">Verify</h2>
<pre class="overflow-visible! px-0!" data-start="4527" data-end="4644"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>oc </span><span class="ͼl">get</span><span> pods </span><span class="ͼn">-n</span><span> &lt;license-plate&gt;-dev</span><br><span>oc </span><span class="ͼl">get</span><span> svc </span><span class="ͼn">-n</span><span> &lt;license-plate&gt;-dev</span><br><span>oc </span><span class="ͼl">get</span><span> routes </span><span class="ͼn">-n</span><span> &lt;license-plate&gt;-dev</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="39amyn" data-start="4646" data-end="4661">Health Check</h2>
<pre class="overflow-visible! px-0!" data-start="4663" data-end="4739"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">curl</span><span> https://common-notify-dev.apps.gold.devops.gov.bc.ca/health</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="4741" data-end="4744">
<h1 data-section-id="1cvk4rk" data-start="4746" data-end="4773">Phase 5 – TEST Deployment</h1>
<h2 data-section-id="jhvz0q" data-start="4775" data-end="4798">Validation Checklist</h2>
<ul data-start="4800" data-end="4940">
<li data-section-id="1gchn2m" data-start="4800" data-end="4816">
E2E tests pass
</li>
<li data-section-id="1e13f7e" data-start="4817" data-end="4846">
Database connectivity works
</li>
<li data-section-id="v9geba" data-start="4847" data-end="4873">
Redis connectivity works
</li>
<li data-section-id="1vqng2s" data-start="4874" data-end="4905">
API Gateway integration works
</li>
<li data-section-id="gf8sf3" data-start="4906" data-end="4940">
Notifications function correctly
</li>
</ul>
<hr data-start="4942" data-end="4945">
<h1 data-section-id="1w67n8c" data-start="4947" data-end="4974">Phase 6 – PROD Deployment</h1>
<h2 data-section-id="i709al" data-start="4976" data-end="5000">Production Validation</h2>
<ul data-start="5002" data-end="5124">
<li data-section-id="kihzgu" data-start="5002" data-end="5029">
Multiple replicas healthy
</li>
<li data-section-id="1wgjr29" data-start="5030" data-end="5050">
Monitoring enabled
</li>
<li data-section-id="7u7pmh" data-start="5051" data-end="5071">
Backups configured
</li>
<li data-section-id="15fl3r1" data-start="5072" data-end="5096">
DR readiness confirmed
</li>
<li data-section-id="7vb538" data-start="5097" data-end="5124">
SSL certificates verified
</li>
</ul>
<hr data-start="5126" data-end="5129">
<h1 data-section-id="1suc5vn" data-start="5131" data-end="5146">Rollback Plan</h1>
<h1 data-section-id="wzj1zz" data-start="5148" data-end="5171">Option 1 – Git Revert</h1>
<pre class="overflow-visible! px-0!" data-start="5173" data-end="5235"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">git</span><span> revert &lt;migration-commit&gt;</span><br><span class="ͼl">git</span><span> push origin main</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h1 data-section-id="jbq32e" data-start="5237" data-end="5268">Option 2 – OpenShift Rollback</h1>
<pre class="overflow-visible! px-0!" data-start="5270" data-end="5335"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>oc rollout undo deployment/common-notify-prod-backend</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="5337" data-end="5340">
<h1 data-section-id="1segi89" data-start="5342" data-end="5364">Validation Checklist</h1>
<h2 data-section-id="1hryj3m" data-start="5366" data-end="5372">DEV</h2>
<ul data-start="5374" data-end="5464">
<li data-section-id="tybh2d" data-start="5374" data-end="5388">
Pods healthy
</li>
<li data-section-id="lonr4h" data-start="5389" data-end="5409">
Services reachable
</li>
<li data-section-id="crayma" data-start="5410" data-end="5426">
Routes created
</li>
<li data-section-id="nl8ezq" data-start="5427" data-end="5443">
Logs available
</li>
<li data-section-id="1gg1t5t" data-start="5444" data-end="5464">
Metrics collecting
</li>
</ul>
<h2 data-section-id="1xwahxv" data-start="5466" data-end="5473">TEST</h2>
<ul data-start="5475" data-end="5549">
<li data-section-id="1l0l6jm" data-start="5475" data-end="5499">
Integration tests pass
</li>
<li data-section-id="19dpy4a" data-start="5500" data-end="5519">
API Gateway works
</li>
<li data-section-id="1yjgr87" data-start="5520" data-end="5549">
Database migrations applied
</li>
</ul>
<h2 data-section-id="1xwd6x8" data-start="5551" data-end="5558">PROD</h2>
<ul data-start="5560" data-end="5616">
<li data-section-id="43gwsn" data-start="5560" data-end="5573">
HA verified
</li>
<li data-section-id="d2fnl4" data-start="5574" data-end="5593">
Monitoring active
</li>
<li data-section-id="1wle2mt" data-start="5594" data-end="5604">
DR ready
</li>
<li data-section-id="1kifj0y" data-start="5605" data-end="5616">
SSL valid
</li>
</ul>
<hr data-start="5618" data-end="5621">
<h1 data-section-id="1bujgeb" data-start="5623" data-end="5640">Important Notes</h1>
<ul data-start="5642" data-end="5837">
<li data-section-id="vw0fjx" data-start="5642" data-end="5676">
Gold includes Calgary DR support
</li>
<li data-section-id="168k7tz" data-start="5677" data-end="5717">
Storage classes may differ from Silver
</li>
<li data-section-id="1bs7nux" data-start="5718" data-end="5755">
Validate network policies carefully
</li>
<li data-section-id="3m491t" data-start="5756" data-end="5788">
Review Sysdig/Loki integration
</li>
<li data-section-id="1ap0bsd" data-start="5789" data-end="5837">
Cost recovery may apply in future fiscal years
</li>
</ul>
<hr data-start="5839" data-end="5842">
<h1 data-section-id="kaa4su" data-start="5844" data-end="5861">Useful Commands</h1>
<h2 data-section-id="19lb0sw" data-start="5863" data-end="5893">Search Namespace References</h2>
<pre class="overflow-visible! px-0!" data-start="5895" data-end="5925"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">grep</span><span> </span><span class="ͼn">-r</span><span> </span><span class="ͼk">"f6bc3f"</span><span> .</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="k3w8o4" data-start="5927" data-end="5954">Search Silver References</h2>
<pre class="overflow-visible! px-0!" data-start="5956" data-end="6003"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">grep</span><span> </span><span class="ͼn">-r</span><span> </span><span class="ͼk">"silver.devops.gov.bc.ca"</span><span> .</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-section-id="14hyypt" data-start="6005" data-end="6028">Search Route Domains</h2>
<pre class="overflow-visible! px-0!" data-start="6030" data-end="6082"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼd ͼr"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span class="ͼl">grep</span><span> </span><span class="ͼn">-r</span><span> </span><span class="ͼk">"apps.silver.devops.gov.bc.ca"</span><span> .</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<hr data-start="6084" data-end="6087">
<h1 data-section-id="afoywu" data-start="6089" data-end="6101">References</h1>
<ul data-start="6103" data-end="6226">
<li data-section-id="b98gya" data-start="6103" data-end="6139">
BC Gov Private Cloud Hosting Tiers
</li>
<li data-section-id="1xtcw2x" data-start="6140" data-end="6167">
Platform Product Registry
</li>
<li data-section-id="ufeqy6" data-start="6168" data-end="6193">
OpenShift Documentation
</li>
<li data-section-id="1rdxjeh" data-start="6194" data-end="6226">
<a data-start="6196" data-end="6226" class="decorated-link cursor-pointer" rel="noopener">PlatformServicesTeam@gov.bc.ca</a>
</li>
</ul>
