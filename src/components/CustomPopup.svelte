<script>
  import { createEventDispatcher } from 'svelte';

  export let title = '';
  export let content; // Can be string or Svelte component/HTML
  export let isOpen = false;

  const dispatch = createEventDispatcher();

  function handleClose() {
    isOpen = false;
    dispatch('close');
  }

  function handleBackdropClick(event) {
    // Only close if clicked directly on the backdrop, not on the modal content
    if (event.target === event.currentTarget) {
      handleClose();
    }
  }

  // Optional: Add a ref to the modal content for accessibility or other interactions
  let modalRef;
</script>

{#if isOpen}
  <div class="custom-modal-backdrop" on:click={handleBackdropClick}>
    <div bind:this={modalRef} class="custom-modal-content" role="dialog" aria-modal="true" aria-labelledby="modal-title">
      <div class="custom-modal-header">
        <h3 id="modal-title" class="custom-modal-title">{title}</h3>
        <button class="custom-modal-close-button" on:click={handleClose} aria-label="Close modal">
          <svg class="custom-modal-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path
              d="M6 18L18 6M6 6l12 12"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
            />
          </svg>
        </button>
      </div>

      <div class="custom-modal-body">
        {#if typeof content === 'string'}
          <p class="custom-modal-text">{content}</p>
        {:else}
          <svelte:component this={content} />
        {/if}
      </div>

      <div class="custom-modal-footer">
        <button class="custom-modal-action-button" on:click={handleClose}>
          Got it
        </button>
      </div>
    </div>
  </div>
{/if}

<style>
  /* Variables for easy customization */
  :root {
    --modal-backdrop-bg: rgba(0, 0, 0, 0.4);
    --modal-backdrop-blur: 4px; /* Slightly more blur for eye-friendliness */
    --modal-bg: #ffffff;
    --modal-border-color: #e0e0e0;
    --modal-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.15), 0 4px 10px -2px rgba(0, 0, 0, 0.08);
    --modal-title-color: #2c3e50; /* Darker blue-gray */
    --modal-text-color: #5d6d7e; /* Medium blue-gray */
    --modal-close-button-color: #a0a0a0;
    --modal-close-button-hover-color: #7f8c8d;
    --modal-close-button-hover-bg: #f5f5f5;
    --modal-action-button-bg: #f0f0f0;
    --modal-action-button-color: #4e6a87;
    --modal-action-button-hover-bg: #e0e0e0;
    --modal-accent-color: #3498db; /* A friendly blue */
  }

  .custom-modal-backdrop {
    position: fixed;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    background-color: var(--modal-backdrop-bg);
    backdrop-filter: blur(var(--modal-backdrop-blur));
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem; /* p-4 */
    z-index: 50;
    animation: fadeIn 0.2s ease-out;
  }

  .custom-modal-content {
    background-color: var(--modal-bg);
    border-radius: 0.75rem; /* rounded-xl */
    padding: 1.5rem; /* p-6 */
    max-width: 32rem; /* max-w-lg */
    width: 100%;
    box-shadow: var(--modal-shadow);
    border: 1px solid var(--modal-border-color);
    transform: scale(0.95);
    opacity: 0;
    animation: zoomIn 0.2s ease-out forwards;
  }

  .custom-modal-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 1rem; /* mb-4 */
  }

  .custom-modal-title {
    font-size: 1.25rem; /* text-xl */
    font-weight: 600; /* font-semibold */
    letter-spacing: -0.025em; /* tracking-tight */
    color: var(--modal-title-color);
  }

  .custom-modal-close-button {
    padding: 0.375rem; /* p-1.5 */
    border-radius: 9999px; /* rounded-full */
    color: var(--modal-close-button-color);
    background: none;
    border: none;
    cursor: pointer;
    transition: color 150ms ease, background-color 150ms ease;
  }

  .custom-modal-close-button:hover {
    color: var(--modal-close-button-hover-color);
    background-color: var(--modal-close-button-hover-bg);
  }

  .custom-modal-icon {
    width: 1.25rem; /* w-5 */
    height: 1.25rem; /* h-5 */
    fill: none;
    stroke: currentColor;
  }

  .custom-modal-body {
    /* Mimicking some basic prose styles */
    font-size: 0.9375rem; /* Slightly larger than text-sm */
    line-height: 1.6;
    color: var(--modal-text-color);
  }

  .custom-modal-text {
    color: var(--modal-text-color); /* text-gray-600 */
    line-height: 1.625; /* leading-relaxed */
  }

  .custom-modal-footer {
    margin-top: 1.5rem; /* mt-6 */
    display: flex;
    justify-content: flex-end;
  }

  .custom-modal-action-button {
    padding: 0.5rem 1rem; /* px-4 py-2 */
    font-size: 0.875rem; /* text-sm */
    font-weight: 500; /* font-medium */
    background-color: var(--modal-action-button-bg);
    color: var(--modal-action-button-color);
    border-radius: 0.5rem; /* rounded-lg */
    border: 1px solid var(--modal-border-color); /* Added for better definition */
    cursor: pointer;
    transition: background-color 150ms ease, color 150ms ease, border-color 150ms ease;
  }

  .custom-modal-action-button:hover {
    background-color: var(--modal-action-button-hover-bg);
    border-color: var(--modal-accent-color); /* Accent on hover */
  }

  /* Animations for smoother appearance */
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }

  @keyframes zoomIn {
    from { transform: scale(0.95); opacity: 0; }
    to { transform: scale(1); opacity: 1; }
  }
</style>
