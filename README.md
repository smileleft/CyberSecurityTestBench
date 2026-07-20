# Cyber Security Test Bench

## Requirements

- **HAL**: 벤더 SDK 차이를 상위에서 완전히 숨김 (Strategy + Factory 패턴)
- **컨텍스트 매니저**: Python `__enter__`/`__exit__` (또는 `contextlib.contextmanager`)를 통해 장치 open/close, lock 획득/해제를 언어 차원에서 강제
- **프로세스 격리**: 드라이버는 벤더 SDK(대개 C/C++ 바인딩, 크래시 위험 높음)를 감싸는 별도 OS 프로세스. IPC로만 통신하므로 드라이버가 죽어도 오케스트레이터는 생존


## Structure

```bash
backend/
├── hal/
│   ├── interfaces.py        # ICanDevice, IV2xDevice 등 ABC
│   ├── models.py             # CanFrame, V2xMessage
│   ├── factory.py            # CanDeviceFactory, V2xDeviceFactory
│   ├── exceptions.py         # HalError, DeviceDisconnectedError
│   └── resource_manager.py   # TestResourceManager
├── drivers/
│   ├── process_host.py       # DriverProcessHost (감독자)
│   ├── vector/
│   │   ├── proxy.py           # VectorCanProxy (부모 프로세스에서 사용)
│   │   └── real_driver.py     # VectorRealDriver (자식 프로세스에서만 import)
│   ├── kvaser/
│   │   ├── proxy.py
│   │   └── real_driver.py
│   └── rohde_schwarz/
│       ├── proxy.py
│       └── real_driver.py
├── orchestration/
│   ├── scenario_runner.py
│   └── test_cases/
└── config/
    └── vendor_registry.yaml   # 벤더별 config, 채널 매핑
```

