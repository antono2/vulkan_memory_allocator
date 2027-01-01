# Changelog

All notable changes to this project will be documented in this file.

## 2.7.1

- Align setup and module metadata on Vulkan bindings v3.4.0 and keep setup
  on the declared memory v1.5.0 dependency.
- Preserve mapped-byte writes in the buffer suballocation example across V
  compiler versions and cover them with a regression test.
- Correct the extension-property query for current V pointer checking.
- Use V for setup validation and compatibility diagnostics.

## 2.7.0 - 2026-10-14

- Pin `antono2.memory` v1.5.0 and extend the buffer example with bounded,
  completion-driven upload retirement.
- Submit real buffer copies, observe fences before reuse, exercise upload-ring
  wraparound and backpressure, and verify independent host readback.
- Keep the existing `UploadRing` API and caller-owned synchronization contract.
- Document completion domains, cleanup ordering and portable reproduction steps.
- Make Vulkan descriptor locals compatible with current V pointer checking.
- Discover a transfer-capable queue and run fenced upload checks on Linux with
  Lavapipe and Windows with MSVC/SwiftShader and Vulkan validation enabled.

## 2.6.0 - 2026-09-12

- Add explicit `create_suballocated_image()` and
  `create_suballocated_image_with_options()` APIs while retaining dedicated
  allocation in the existing image APIs.
- Separate reusable blocks by Vulkan memory type and resource class so buffers,
  linear images and optimal images never share a block or create a
  `bufferImageGranularity` boundary.
- Query Vulkan 1.1 dedicated-allocation requirements and honor both required and
  preferred dedicated memory; conservatively use dedicated memory on Vulkan
  1.0.
- Expose the resource class in allocations, events and class-filtered
  fragmentation statistics.
- Reject sparse, disjoint and DRM-format-modifier images in the ordinary image
  suballocation path, which cannot provide their specialized binding rules.
- Add CPU isolation/ownership tests and a lavapipe example proving real optimal
  image sharing alongside separate linear-image and buffer blocks; run every
  real Vulkan workload with the Khronos validation layer in CI.

## 2.5.0 - 2026-09-12

- Add cumulative allocation, fallback, block-reuse, trim and high-water-mark
  counters alongside current allocator statistics.
- Add an opt-in bounded lifecycle event trace with deterministic sequence
  numbers, chronological snapshots, overwrite accounting and resettable
  measurement windows.
- Add a 30,000-operation deterministic block-planner workload that continuously
  verifies ownership, overlap, accounting, memory-type isolation and complete
  coalescing.
- Extend the lavapipe integration example with 1,536 real Vulkan buffer
  allocations, mapped writes, flushes, fragmented reuse and trace validation.
- Keep tracing disabled by default and retain the allocator's existing external
  synchronization contract.

## 2.4.0 - 2026-09-12

- Add explainable, deterministic memory-type ranking for GPU-only, upload,
  readback and automatic usage, with required, preferred and avoided flags.
- Add optional `VK_EXT_memory_budget` discovery, refresh, selection policy and
  per-heap diagnostics with a portable allocator-commitment fallback.
- Add policy-based raw, buffer, dedicated-buffer and image allocation APIs
  while preserving the existing `MemType` entry points.
- Retry allocation after trimming empty blocks and fall through to compatible
  lower-ranked memory types on host/device out-of-memory results.
- Record the selected heap, property flags and containing block size in every
  allocation.
- Add checked `flush`, `flush_range`, `invalidate` and `invalidate_range`
  helpers aligned to the device's `nonCoherentAtomSize`.
- Add policy-selected upload rings and slice-level flush/invalidate helpers
  while retaining the coherent default constructor.
- Document the allocator from a high-level policy/planning/ownership viewpoint
  and exercise policy selection, live budgets and flushing with lavapipe.

## 2.3.2 - 2026-09-12

- Promote the allocation-policy dependency to the production-hardened
  `antono2.memory` v1.4.0 release.
- Validate the pinned memory release in CPU allocator tests and the real
  lavapipe Vulkan suballocation smoke test.

## 2.3.1 - 2026-09-11

- Expose global and per-memory-type free-range, largest-contiguous-range and
  empty-block diagnostics without changing allocation policy.

## 2.3.0 - 2026-09-11

- Migrate the allocation-policy dependency to the canonical `antono2.memory`
  module and pin it to the immutable v1.1.0 release.

## 2.2.0 - 2026-09-10

- Pin the allocation-policy dependency to the immutable v1.0.3 short-name
  release, superseded by the canonical dependency in v2.3.0.
- Return a local `UploadRingStats` value from `UploadRing.stats()` so the public
  Vulkan API does not expose the underlying policy module's type.
- Share one reference-counted Vulkan mapping across mapped suballocations in the
  same block, allowing production consumers to keep multiple staging ranges
  mapped concurrently.

## 2.1.1 - 2026-09-10

- Pin the general allocation dependency to `memory` v0.2.0 so released
  `generic_pool` imports remain reproducible when the module is renamed.

## 2.1.0 - 2026-09-10

- Free dedicated allocation blocks immediately on release while retaining
  reusable shared buffer blocks.
- Add `UploadRing`, a dedicated persistently mapped staging buffer with aligned
  FIFO allocation, checked retirement, wraparound and occupancy statistics.

## 2.0.0 - 2026-09-10

- Suballocate aligned buffer ranges from reusable, memory-type-specific
  `VkDeviceMemory` blocks using `generic_pool.RangeAllocator` while keeping
  images in isolated dedicated blocks.
- Add configurable preferred block size and maximum block count.
- Add allocator commitment and occupancy statistics.
- Add explicit empty-block trimming while retaining blocks for reuse by default.
- Validate allocation ownership before mapping, unmapping or releasing ranges.
- Add deterministic CPU-only policy tests and a real Vulkan buffer smoke test.
