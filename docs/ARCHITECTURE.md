# sglang 소프트웨어 설계

SGLang is a high-performance serving framework for large language models and multimodal models.


### 실행과 구성

`sgl-model-gateway/src/lib.rs`, `sgl-model-gateway/src/main.rs`, `sgl-model-gateway/src/server.rs`, `experimental/sgl-router/src/lib.rs`, `experimental/sgl-router/src/main.rs`, `python/sglang/cli/main.py`, `rust/sglang-grpc/src/lib.rs`, `rust/sglang-grpc/src/server.rs`

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `sgl-model-gateway/src/main.rs` | `parse_prefill_args`, `fmt`, `parse_role_mapping`, `parse_control_plane_api_key`, `build_control_plane_auth_config` |
| `sgl-model-gateway/src/server.rs` | `parse_function_call`, `parse_reasoning`, `sink_handler`, `liveness`, `readiness` |
| `experimental/sgl-router/src/main.rs` | `init_tracing`, `install_bootstrap_subscriber`, `install_signal_handlers`, `main`, `shutdown_signal` |
| `python/sglang/cli/main.py` | `version`, `main` |
| `rust/sglang-grpc/src/lib.rs` | `shutdown`, `is_alive`, `try_get_attr`, `try_get_attr_str`, `try_get_attr_i32` |
| `rust/sglang-grpc/src/server.rs` | `resolve_max_message_size`, `pyerr_to_status`, `recv_chunk_with_timeout`, `new`, `disarm` |
| `rust/sglang-mm/src/lib.rs` | `_multimodal` |

### 소스 배치

추적 파일이 있는 주요 경로는 `python/`, `docs/`, `sgl-model-gateway/`, `scripts/`, `benchmark/`, `rust/`, `experimental/`입니다.

### 변경 검증

관련 검사는 `experimental/sgl-router/sgl-kv-indexer/tests/common/id.rs`, `experimental/sgl-router/sgl-kv-indexer/tests/common/kv.rs`, `experimental/sgl-router/sgl-kv-indexer/tests/common/net.rs`, `experimental/sgl-router/sgl-kv-indexer/tests/grpc_contract.rs`, `experimental/sgl-router/sgl-kv-indexer/tests/memory_integration.rs`, `experimental/sgl-router/tests/component/discovery/mod.rs`, `experimental/sgl-router/tests/component/discovery/static_urls.rs`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`docs/AGENTS.md`, `docs/CONTRIBUTING.md`

### 적용 문서

- `docs/AGENTS.md` (381행)
- `docs/CONTRIBUTING.md` (34행)

### 빌드와 입력 데이터

- 주요 추적 파일은 `rust/Cargo.toml`, `sgl-model-gateway/Cargo.toml`, `experimental/sgl-router/Cargo.toml`, `rust/sglang-grpc/Cargo.toml`, `rust/sglang-mm/Cargo.toml`, `rust/sglang-server/Cargo.toml`, `experimental/sgl-router/sgl-kv-indexer/Cargo.toml`, `sgl-model-gateway/bindings/golang/Cargo.toml`, `sgl-model-gateway/build.rs`, `rust/sglang-grpc/build.rs`, `sgl-model-gateway/benches/consistent_hash_bench.rs`, `sgl-model-gateway/benches/manual_policy_benchmark.rs`, `sgl-model-gateway/benches/request_processing.rs`, `sgl-model-gateway/benches/router_registry_bench.rs`, `sgl-model-gateway/benches/streaming_utils_bench.rs`, `sgl-model-gateway/benches/tree_benchmark.rs`입니다.

### 구성요소 간 처리 흐름

- `python/sglang/cli/main.py:12` · `main` → {`version`}

검토 기준 커밋은 `978244d67148cff189dd849287528b65578426e4`입니다.
