import React from "react";
import { motion } from "framer-motion";
import { Beaker, ShieldCheck, Truck, Mail, Search, FileText, FlaskConical, ShoppingCart, Lock, Scale, ClipboardCheck } from "lucide-react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";

const products = [
  {
    name: "Tirzepatide",
    strength: "60 mg",
    price: "$200",
    category: "Villain Peptide",
    lot: "VP-TZ60-0526A",
    purity: "COA available by batch",
    note: "Lyophilized research peptide. Premium villain series.",
    shipping: "Free Shipping",
    storage: "Store according to label and COA guidance.",
  },
  {
    name: "Retatrutide",
    strength: "20 mg",
    price: "$170",
    category: "Villain Peptide",
    lot: "VP-RT20-0526A",
    purity: "COA available by batch",
    note: "High-purity research compound with batch traceability.",
    shipping: "Free Shipping",
    storage: "Store according to label and COA guidance.",
  },
];

const features = [
  { icon: ShieldCheck, title: "Quality Focused", text: "Batch records, clear labeling, and documentation-first handling." },
  { icon: FileText, title: "COA Available", text: "Certificates of analysis can be listed by lot number for transparency." },
  { icon: Truck, title: "Careful Fulfillment", text: "Temperature-aware packaging language can be added where appropriate." },
];

export default function PeptideWebsiteLandingPage() {
  return (
    <div className="min-h-screen min-h-screen bg-gradient-to-br from-purple-950 via-zinc-950 to-green-950 text-white">
      <header className="border-b border-white/10 bg-zinc-950/90 backdrop-blur">
        <div className="mx-auto flex max-w-7xl items-center justify-between px-6 py-5">
          <div className="flex items-center gap-3">
            <div className="flex h-10 w-10 items-center justify-center rounded-2xl bg-white text-zinc-950">
              <FlaskConical className="h-5 w-5" />
            </div>
            <div>
              <p className="text-lg font-bold tracking-tight">Villain Peptides</p>
              <p className="text-xs text-zinc-400">Research use only • Villain Series</p>
            </div>
          </div>
          <nav className="hidden gap-8 text-sm text-zinc-300 md:flex">
            <a href="#products" className="hover:text-white">Products</a>
            <a href="#batch" className="hover:text-white">Batch Lookup</a>
            <a href="#checkout" className="hover:text-white">Checkout</a>
            <a href="#legal" className="hover:text-white">Legal</a>
            <a href="#contact" className="hover:text-white">Contact</a>
          </nav>
          <Button className="rounded-2xl bg-white text-zinc-950 hover:bg-zinc-200">Request COA</Button>
        </div>
      </header>

      <main>
        <section className="relative overflow-hidden">
          <div className="absolute inset-0 bg-[radial-gradient(circle_at_top_right,rgba(255,255,255,0.18),transparent_35%),radial-gradient(circle_at_bottom_left,rgba(113,113,122,0.25),transparent_40%)]" />
          <div className="relative mx-auto grid max-w-7xl gap-10 px-6 py-24 md:grid-cols-2 md:items-center">
            <motion.div initial={{ opacity: 0, y: 18 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }}>
              <div className="mb-5 inline-flex items-center gap-2 rounded-full border border-white/15 bg-white/5 px-4 py-2 text-sm text-zinc-300">
                <Beaker className="h-4 w-4" /> Laboratory research materials
              </div>
              <h1 className="text-5xl font-black tracking-tight md:text-7xl">
                Villain-grade research peptides for elite labs.
              </h1>
              <p className="mt-6 max-w-xl text-lg leading-8 text-zinc-300">
                A clean, documentation-first website template for peptide listings, batch transparency, COA requests, and professional inquiries.
              </p>
              <div className="mt-8 flex flex-col gap-3 sm:flex-row">
                <Button className="rounded-2xl bg-white px-7 py-6 text-zinc-950 hover:bg-zinc-200">View Catalog</Button>
                <Button variant="outline" className="rounded-2xl border-white/20 px-7 py-6 text-white hover:bg-white/10">Contact Us</Button>
              </div>
              <p className="mt-5 text-xs leading-5 text-zinc-500">
                Disclaimer: Villain Peptides products are strictly for laboratory research use only. Not for human consumption, medical use, diagnosis, treatment, or prevention of disease.
              </p>
            </motion.div>

            <motion.div initial={{ opacity: 0, scale: 0.96 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.7 }}>
              <Card className="rounded-[2rem] border-white/10 bg-white/10 shadow-2xl backdrop-blur">
                <CardContent className="p-6">
                  <div className="rounded-[1.5rem] bg-zinc-950/80 p-6">
                    <div className="mb-6 flex items-center justify-between">
                      <div>
                        <p className="text-sm text-zinc-400">Featured batch</p>
                        <h2 className="text-2xl font-bold text-white">Tirzepatide 60 mg</h2>
                      </div>
                      <div className="rounded-2xl bg-emerald-400/10 px-3 py-2 text-xs font-semibold text-emerald-300">COA Ready</div>
                    </div>
                    <div className="space-y-4 text-sm">
                      <div className="flex justify-between border-b border-white/10 pb-3"><span className="text-zinc-400">Format</span><span>Lyophilized vial</span></div>
                      <div className="flex justify-between border-b border-white/10 pb-3"><span className="text-zinc-400">Use</span><span>Research only</span></div>
                      <div className="flex justify-between border-b border-white/10 pb-3"><span className="text-zinc-400">Documentation</span><span>Batch COA</span></div>
                      <div className="flex justify-between"><span className="text-zinc-400">Storage</span><span>See label guidance</span></div>
                    </div>
                  </div>
                </CardContent>
              </Card>
            </motion.div>
          </div>
        </section>

        <section id="quality" className="mx-auto max-w-7xl px-6 py-16">
          <div className="grid gap-5 md:grid-cols-3">
            {features.map((item) => (
              <Card key={item.title} className="rounded-3xl border-white/10 bg-white/[0.06] text-white">
                <CardContent className="p-6">
                  <item.icon className="mb-4 h-7 w-7" />
                  <h3 className="text-xl font-bold">{item.title}</h3>
                  <p className="mt-3 text-sm leading-6 text-zinc-400">{item.text}</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </section>

        <section id="products" className="mx-auto max-w-7xl px-6 py-16">
          <div className="mb-8 flex flex-col justify-between gap-4 md:flex-row md:items-end">
            <div>
              <p className="text-sm uppercase tracking-[0.3em] text-zinc-500">Catalog</p>
              <h2 className="mt-2 text-4xl font-black">Research Products</h2>
            </div>
            <div className="flex items-center gap-2 rounded-2xl border border-white/10 bg-white/5 px-4 py-3 text-zinc-400">
              <Search className="h-4 w-4" /> Search by compound, strength, or lot
            </div>
          </div>

          <div className="grid gap-5 md:grid-cols-4">
            {products.map((product) => (
              <Card key={product.name} className="rounded-3xl border-white/10 bg-white/[0.06] text-white transition hover:bg-white/[0.09]">
                <CardContent className="p-6">
                  <p className="text-xs font-semibold uppercase tracking-widest text-zinc-500">{product.category}</p>
                  <h3 className="mt-4 text-2xl font-bold">{product.name}</h3>
                  <p className="mt-1 text-lg text-zinc-300">{product.strength}</p>
                  <p className="text-xl font-bold text-green-400">{product.price}</p>
                  <p className="mt-5 min-h-16 text-sm leading-6 text-zinc-400">{product.note}</p>
                  <p className="text-xs text-purple-300 mt-2">{product.shipping}</p>
                  <Button variant="outline" className="mt-6 w-full rounded-2xl border-white/15 text-white hover:bg-white/10">View Details</Button>
                </CardContent>
              </Card>
            ))}
          </div>
        </section>

        <section id="batch" className="mx-auto max-w-7xl px-6 py-16">
          <div className="mb-8">
            <p className="text-sm uppercase tracking-[0.3em] text-green-400">Verification</p>
            <h2 className="mt-2 text-4xl font-black">Batch & COA Lookup</h2>
            <p className="mt-3 max-w-2xl text-zinc-400">Enter a lot number from the vial label to request or verify documentation for research records.</p>
          </div>
          <Card className="rounded-[2rem] border-purple-500/20 bg-white/[0.06] text-white">
            <CardContent className="grid gap-5 p-6 md:grid-cols-[1fr_auto] md:p-8">
              <input className="w-full rounded-2xl border border-white/10 bg-zinc-950 px-4 py-4 text-white outline-none focus:border-green-400" placeholder="Example: VP-TZ60-0526A" />
              <Button className="rounded-2xl bg-green-400 px-8 py-6 font-bold text-zinc-950 hover:bg-green-300">Lookup COA</Button>
              <div className="md:col-span-2 grid gap-4 md:grid-cols-2">
                {products.map((product) => (
                  <div key={product.lot} className="rounded-2xl border border-white/10 bg-zinc-950/70 p-5">
                    <p className="text-xs uppercase tracking-widest text-purple-300">{product.name}</p>
                    <p className="mt-2 font-mono text-sm text-zinc-300">Lot: {product.lot}</p>
                    <p className="mt-1 text-sm text-green-300">{product.purity}</p>
                  </div>
                ))}
              </div>
            </CardContent>
          </Card>
        </section>

        <section id="details" className="mx-auto max-w-7xl px-6 py-16">
          <div className="mb-8">
            <p className="text-sm uppercase tracking-[0.3em] text-purple-300">Product Pages</p>
            <h2 className="mt-2 text-4xl font-black">Research Product Details</h2>
          </div>
          <div className="grid gap-6 lg:grid-cols-2">
            {products.map((product) => (
              <Card key={product.name + "details"} className="rounded-[2rem] border-white/10 bg-gradient-to-br from-purple-950/70 to-zinc-950 text-white">
                <CardContent className="p-6 md:p-8">
                  <div className="mb-5 flex flex-col gap-3 sm:flex-row sm:items-start sm:justify-between">
                    <div>
                      <p className="text-xs uppercase tracking-widest text-green-300">{product.category}</p>
                      <h3 className="mt-2 text-3xl font-black">{product.name}</h3>
                      <p className="text-zinc-300">{product.strength}</p>
                    </div>
                    <div className="rounded-2xl bg-green-400 px-4 py-3 text-xl font-black text-zinc-950">{product.price}</div>
                  </div>
                  <div className="grid gap-3 text-sm">
                    <div className="flex items-center justify-between rounded-2xl bg-white/5 p-4"><span className="text-zinc-400">Batch Number</span><span className="font-mono">{product.lot}</span></div>
                    <div className="flex items-center justify-between rounded-2xl bg-white/5 p-4"><span className="text-zinc-400">Documentation</span><span>{product.purity}</span></div>
                    <div className="flex items-center justify-between rounded-2xl bg-white/5 p-4"><span className="text-zinc-400">Shipping</span><span className="text-green-300">{product.shipping}</span></div>
                    <div className="rounded-2xl bg-white/5 p-4"><span className="text-zinc-400">Storage: </span>{product.storage}</div>
                  </div>
                  <p className="mt-5 text-xs leading-5 text-zinc-500">Research use only. Not for human consumption. No dosing, medical, or therapeutic guidance is provided.</p>
                </CardContent>
              </Card>
            ))}
          </div>
        </section>

        <section id="checkout" className="mx-auto max-w-7xl px-6 py-16">
          <div className="mb-8">
            <p className="text-sm uppercase tracking-[0.3em] text-green-400">Secure Order Request</p>
            <h2 className="mt-2 text-4xl font-black">Checkout-Style Request</h2>
            <p className="mt-3 max-w-2xl text-zinc-400">This section is designed like checkout, but can be used as an inquiry/order-request flow before connecting any payment processor.</p>
          </div>
          <Card className="rounded-[2rem] border-green-400/20 bg-white text-zinc-950">
            <CardContent className="grid gap-8 p-6 md:grid-cols-2 md:p-10">
              <div>
                <div className="mb-5 flex items-center gap-3"><ShoppingCart className="h-7 w-7" /><h3 className="text-2xl font-black">Order Summary</h3></div>
                <div className="space-y-4">
                  {products.map((product) => (
                    <div key={product.name + "cart"} className="flex items-center justify-between rounded-2xl border border-zinc-200 p-4">
                      <div><p className="font-bold">{product.name} {product.strength}</p><p className="text-xs text-zinc-500">{product.shipping}</p></div>
                      <p className="font-black">{product.price}</p>
                    </div>
                  ))}
                  <div className="flex justify-between border-t border-zinc-200 pt-4 text-lg font-black"><span>Total</span><span>$370</span></div>
                </div>
                <p className="mt-4 flex items-center gap-2 text-xs text-zinc-500"><Lock className="h-4 w-4" /> Payment processor connection should be reviewed for compliance before launch.</p>
              </div>
              <div className="space-y-3">
                <input className="w-full rounded-2xl border border-zinc-200 px-4 py-4" placeholder="Full name" />
                <input className="w-full rounded-2xl border border-zinc-200 px-4 py-4" placeholder="Email" />
                <input className="w-full rounded-2xl border border-zinc-200 px-4 py-4" placeholder="Shipping state / region" />
                <textarea className="min-h-28 w-full rounded-2xl border border-zinc-200 px-4 py-4" placeholder="Research organization / notes" />
                <Button className="w-full rounded-2xl bg-zinc-950 py-6 text-white hover:bg-zinc-800">Submit Order Request</Button>
              </div>
            </CardContent>
          </Card>
        </section>

        <section id="legal" className="mx-auto max-w-7xl px-6 py-16">
          <div className="mb-8">
            <p className="text-sm uppercase tracking-[0.3em] text-purple-300">Compliance</p>
            <h2 className="mt-2 text-4xl font-black">Legal Pages</h2>
          </div>
          <div className="grid gap-5 md:grid-cols-3">
            <Card className="rounded-3xl border-white/10 bg-white/[0.06] text-white"><CardContent className="p-6"><Scale className="mb-4 h-7 w-7 text-green-300" /><h3 className="text-xl font-bold">Terms of Use</h3><p className="mt-3 text-sm leading-6 text-zinc-400">All products are sold strictly for laboratory research. Buyer agrees products are not for human or veterinary consumption.</p></CardContent></Card>
            <Card className="rounded-3xl border-white/10 bg-white/[0.06] text-white"><CardContent className="p-6"><ClipboardCheck className="mb-4 h-7 w-7 text-green-300" /><h3 className="text-xl font-bold">Research Disclaimer</h3><p className="mt-3 text-sm leading-6 text-zinc-400">No statements on this website are medical advice. No claims are made regarding diagnosis, treatment, prevention, or cure.</p></CardContent></Card>
            <Card className="rounded-3xl border-white/10 bg-white/[0.06] text-white"><CardContent className="p-6"><Lock className="mb-4 h-7 w-7 text-green-300" /><h3 className="text-xl font-bold">Privacy Policy</h3><p className="mt-3 text-sm leading-6 text-zinc-400">Customer inquiry details are used only for documentation requests, communication, fulfillment review, and compliance records.</p></CardContent></Card>
          </div>
        </section>

        <section id="contact" className="mx-auto max-w-7xl px-6 py-20">
          <Card className="rounded-[2rem] border-white/10 bg-white text-zinc-950">
            <CardContent className="grid gap-8 p-8 md:grid-cols-2 md:p-12">
              <div>
                <Mail className="mb-4 h-8 w-8" />
                <h2 className="text-4xl font-black">Request documentation or wholesale info.</h2>
                <p className="mt-4 text-zinc-600">Use this section for a contact form, COA lookup, lab verification, or business inquiry intake.</p>
              </div>
              <div className="space-y-3">
                <input className="w-full rounded-2xl border border-zinc-200 px-4 py-4" placeholder="Name" />
                <input className="w-full rounded-2xl border border-zinc-200 px-4 py-4" placeholder="Email" />
                <textarea className="min-h-32 w-full rounded-2xl border border-zinc-200 px-4 py-4" placeholder="Message" />
                <Button className="w-full rounded-2xl bg-zinc-950 py-6 text-white hover:bg-zinc-800">Send Inquiry</Button>
              </div>
            </CardContent>
          </Card>
        </section>
      </main>

      <footer className="border-t border-white/10 px-6 py-8 text-center text-xs leading-6 text-zinc-500">
        © 2026 Villain Peptides. Research use only. Not for human consumption. Free shipping shown for eligible research orders. Final legal review recommended before accepting payments.
      </footer>
    </div>
  );
}
