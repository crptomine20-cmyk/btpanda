<script lang="ts">
  import { onMount } from "svelte";
  import { fade, fly } from "svelte/transition";
  import Icon from "@iconify/svelte";

  // Mock Notifications Data
  const notifications = [
    {
      id: 3,
      title: "Official Notice of Bitpanda Account Suspension",
      message:
        "Hello Don,\n\nWe regret to inform you that your investment account has been temporarily suspended due to the failure to meet the required deposit obligations within the stipulated timeframe.\n\nPlease note that account activities may remain restricted until the outstanding requirements have been reviewed and resolved in accordance with the applicable investment terms.\n\nKindly contact our support team for clarification and information on the necessary steps toward account reactivation.\n\nThank you for your understanding.",
      date: "December 21, 2026 10:00 am",
      read: false,
      icon: "mdi:account-cancel-outline",
      color: "text-red-400",
      bg: "bg-red-500/10",
    },
    {
      id: 2,
      title: "Withdrawals Now Available on BitPanda",
      message:
        "We are pleased to announce that withdrawals are now successfully available on Bitpanda. Thank you for your continued support in reaching this milestone.\n\nWe remain committed to improving your experience with more features to come.",
      date: "April 1, 2026 9:00 am",
      read: false,
      icon: "mdi:bank-transfer-out",
      color: "text-secondary",
      bg: "bg-secondary/10",
    },
    {
      id: 1,
      title: "Welcome Back! The launch is finally here.",
      message:
        "Thank you for choosing Bitpanda for your investment journey. We’re committed to making investing simple, secure, and rewarding for every user.\n\nExplore the platform, discover new opportunities, and start growing your assets with confidence.",
      date: "Feb 2, 2026 8:02 am",
      read: false,
      icon: "mdi:party-popper",
      color: "text-secondary",
      bg: "bg-secondary/10",
    },
  ];

  let showContent = false;

  onMount(() => {
    showContent = true;

    // Check local storage for read status
    const readNotifications = JSON.parse(
      localStorage.getItem("readNotifications") || "[]",
    );

    notifications.forEach((n) => {
      // Notification 2 (withdrawals) should always appear unread on first visit
      // It uses sessionStorage so users see the badge once per browser session
      if (n.id === 2) {
        const seenThisSession = sessionStorage.getItem("notif_2_seen");
        if (seenThisSession) {
          n.read = true;
        }
      } else if (readNotifications.includes(n.id)) {
        n.read = true;
      }
    });

    // Mark all as read after viewing
    const unreadIds = notifications.filter((n) => !n.read).map((n) => n.id);
    if (unreadIds.length > 0) {
      const updatedRead = [...new Set([...readNotifications, ...unreadIds])];
      localStorage.setItem("readNotifications", JSON.stringify(updatedRead));

      // Mark notification 2 as seen for this session
      sessionStorage.setItem("notif_2_seen", "true");

      notifications.forEach((n) => (n.read = true));
    }
  });
</script>

<svelte:head>
  <title>Notifications | Bitpanda</title>
</svelte:head>

{#if showContent}
  <div
    class="min-h-screen bg-surface-dark pb-24 pt-8"
    in:fade={{ duration: 300 }}
  >
    <div class="container mx-auto space-y-6 px-4">
      <!-- Header -->
      <header class="flex items-center gap-4 mb-8">
        <a
          href="/dashboard"
          class="btn-ghost p-2 rounded-full hover:bg-white/10 transition-colors"
        >
          <Icon icon="mdi:arrow-left" class="text-2xl text-white" />
        </a>
        <div>
          <h1 class="text-3xl font-bold text-white mb-1">Notifications</h1>
          <p class="text-white/60">Stay updated with latest news</p>
        </div>
      </header>

      <!-- Notifications List -->
      <div class="space-y-4">
        {#each notifications as notification, i}
          <div
            class="glass-card p-6 relative group overflow-hidden"
            in:fly={{ y: 20, delay: i * 100, duration: 500 }}
          >
            {#if !notification.read}
              <div
                class="absolute top-6 right-6 w-3 h-3 bg-secondary rounded-full"
              ></div>
            {/if}

            <div class="flex items-start gap-4">
              <div
                class={`w-12 h-12 rounded-full flex items-center justify-center shrink-0 ${notification.bg} ${notification.color}`}
              >
                <Icon icon={notification.icon} class="text-2xl" />
              </div>
              <div class="flex-1">
                <div class="flex items-start justify-between mb-2 pr-6">
                  <h3 class="text-lg font-bold text-white leading-tight">
                    {notification.title}
                  </h3>
                </div>
                <p
                  class="text-white/70 text-sm leading-relaxed whitespace-pre-line mb-3"
                >
                  {notification.message}
                </p>
                <p class="text-white/40 text-xs">{notification.date}</p>
              </div>
            </div>
          </div>
        {/each}
      </div>

      {#if notifications.length === 0}
        <div class="text-center py-20 text-white/40">
          <Icon
            icon="mdi:bell-off-outline"
            class="text-4xl mx-auto mb-4 opacity-50"
          />
          <p>No new notifications</p>
        </div>
      {/if}
    </div>
  </div>
{/if}
