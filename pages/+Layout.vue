<template>
  <slot />
  <Toaster rich-colors position="top-right" :offset="16" />
</template>

<script setup lang="ts">
import { watch } from "vue";
import { usePageContext } from "vike-vue/usePageContext";
import { Toaster } from "vue-sonner";
import "vue-sonner/style.css";
import "./tailwind.css";

// GoatCounter counts the first page load itself (script tag in +Head.vue);
// count client-side navigations here, skipping private pages like +Head.vue does.
const pageContext = usePageContext();
watch(
  () => pageContext.urlPathname,
  (pathname) => {
    const path = pathname || "/";
    if (pageContext.routeParams?.adminPath) return;
    if (path === "/setup" || path === "/order" || path === "/checkout" || path === "/payment-result" || path.startsWith("/_error")) return;
    (window as unknown as { goatcounter?: { count?: () => void } }).goatcounter?.count?.();
  },
);
</script>
