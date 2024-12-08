`uintptr_t`는 포인터 타입과 같은 크기의 정수 타입이다.<br>
시스템마다 상이할 수 있는 포인터 타입의 크기를 그대로 따라가기 때문에 이식성이 높다.<br>
정수 타입이기 때문에 산술 연산이 편리하다.

**[ 간단한 예시 ]**
```cpp
#pragma pack(1, push)
struct	BmpInfoHeader
{
	uint32_t	size;
	uint32_t	width;
	uint32_t	height;
	uint16_t	color_plane;
	uint16_t	bits_per_pixel;
	uint32_t	compression;
	uint32_t	image_size;
	int32_t		horizontal_resolution;
	int32_t		vertical_resolution;
	uint32_t	color_number;
	uint32_t	color_number_important;
};
#pragma pack(pop)

int	main()
{
	BmpInfoHeader	info_header;
	// ...open file...read before info header...
	// 기준 주소
	uintptr_t	addr_head = reinterpret_cast<uintptr_t>(&info_header);
	uintptr_t	addr_target = reinterpret_cast<uintptr_t>(&info_header.bits_per_pixel);

	infile.seekg(addr_target - addr_head, std::ios::cur);
	infile.read(reinterpret_cast<char*>(&info_header.bits_per_pixel), sizeof(uint16_t));
}
```

1. 구조체를 1바이트 단위로 정렬한다.
  - 컴파일러는 구조체의 가장 크기가 큰 멤버의 타입을 기준으로 멤버들을 정렬하고, 남는 부분은 패딩시킨다. 이를 명시적으로 조정하기 위해 `#pragma pack(...)`를 이용한다.
  - 메모리에 적재된 순서와 파일에 쓰인 순서가 같도록 보장한다.
2. 읽어오고 싶은 데이터의 메모리 상대주소를 계산한다. (바이트 단위)
3. 상대주소를 오프셋 삼아 파일 포인터를 이동시킨다.