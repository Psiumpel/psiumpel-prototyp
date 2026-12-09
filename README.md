# Psiumpel – prototyp testowy (staging)

Klikalna ścieżka pilota kuponu: logowanie kodem z maila → punkty → kupon z Shopify Dev → „Kup” → status z webhooka. Łączy się wyłącznie ze stagingiem Supabase i sklepem deweloperskim Shopify.

Bez sekretów: klucz `sb_publishable_…` jest publiczny z założenia, dane chroni RLS. Źródło: `prototyp/index.html` w repo aplikacji.
