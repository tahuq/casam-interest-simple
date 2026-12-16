# casam-interest-simple design notes

These design notes explain why casam-interest-simple keeps its interest simple report sorted, small and free of runtime dependencies.

Goal: interest simple for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Splitting an amount three ways must place the leftover cent somewhere, so this case is handled explicitly.
