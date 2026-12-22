// Newsletter signup: adds the email to your Resend newsletter segment, then shows /subscribed.html.
// Runs on Vercel. Environment variables (Vercel > Project > Settings > Environment Variables):
//   RESEND_KEY         your Resend API key
//   RESEND_SEGMENT_ID  the ID of your "Wake newsletter" segment in Resend
//   FROM_EMAIL         optional, e.g. "Heartland Dispatch <cole@heartlanddispatch.app>" (for the signup alert)
//   ADMIN_EMAIL        optional, where to send "new signup" alerts (your inbox)

const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/;

module.exports = async (req, res) => {
  if (req.method !== "POST") {
    res.statusCode = 405; return res.end("Method not allowed");
  }
  const go = (path) => { res.statusCode = 303; res.setHeader("Location", path); res.end(); };

  let body = req.body || {};
  if (typeof body === "string") body = Object.fromEntries(new URLSearchParams(body));
  const email = String(body.email || "").trim().toLowerCase();

  if (body.website) return go("/subscribed.html");          // bot filled the hidden field
  if (!EMAIL_RE.test(email) || email.length > 200) return go("/subscribed.html?error=1");

  const key = process.env.RESEND_KEY, seg = process.env.RESEND_SEGMENT_ID;
  if (!key || !seg) { console.error("Missing RESEND_KEY or RESEND_SEGMENT_ID"); return go("/subscribed.html?error=1"); }

  try {
    const r = await fetch("https://api.resend.com/contacts", {
      method: "POST",
      headers: { Authorization: `Bearer ${key}`, "Content-Type": "application/json" },
      body: JSON.stringify({ email, unsubscribed: false, segments: [{ id: seg }] }),
    });
    if (!r.ok) {
      const t = await r.text();
      console.error("Resend contact error", r.status, t);
      if (!/exist/i.test(t)) return go("/subscribed.html?error=1");   // already on the list counts as success
    }
    if (process.env.ADMIN_EMAIL && process.env.FROM_EMAIL) {
      await fetch("https://api.resend.com/emails", {
        method: "POST",
        headers: { Authorization: `Bearer ${key}`, "Content-Type": "application/json" },
        body: JSON.stringify({ from: process.env.FROM_EMAIL, to: [process.env.ADMIN_EMAIL],
          subject: "New newsletter signup", text: `${email} signed up for the free monthly roundup.` }),
      }).catch(() => {});
    }
    return go("/subscribed.html");
  } catch (e) {
    console.error(e); return go("/subscribed.html?error=1");
  }
};
