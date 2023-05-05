# Simple Fake Device 예제

SimpleFakeDevice.rs는 가상의 device를 생성하고, 이 device를 이용하여 block 단위의 data write, read를 할 수 있는 예제입니다. 

이 device는 data를 저장하기 위해 file system에 file을 생성하고, 이 file에 data를 저장합니다. 

_SimpleFakeDevice_ structure는 _BlockDevice_ trait을 구현하고 있는데, _BlockDevice_ trait은 block device에 대한 기본 동작을 정의합니다. 

_SimpleFakeDevice_는 또 _DeviceInfo_ structure와 _Data_ structure를 가지고 있습니다. 

_DeviceInfo_ structure는 device의 정보를 나타내고, _Data_ structure는 device에 저장될 데이터를 나타내고 있습니다. 

_BlockDevice_ trait에는 block device의 기본 동작인 _write_, _read_, _info_, _load_, _flush_ method가 있습니다. 

_write_ method는 block device에 데이터 쓰기 동작을 하고, _read_ method는 block device에서 데이터 읽기 동작을 합니다. 

_info_ method는 device의 정보를 반환합니다.

_load_ method는 파일에서 데이터를 로드하고, _flush_ method는 메모리에 있는 데이터를 파일로 저장합니다. 

_SimpleFakeDevice_는 _BlockDevice_ trait을 구현하므로, _write_, _read_, _info_, _load_, _flush_ 메서드를 모두 구현해야 합니다.


# fn write

write method를 먼저 살펴 보겠습니다. 

~~~~
fn write(&mut self, lba: u64, num_blocks: u64, buffer: Vec<DataBlock>) -> Result<(), String> {
        if !self.is_valid_range(lba, num_blocks) {
            return Err(format!(
                "Invalid range: lba={}, num_blocks={}",
                lba, num_blocks
            ));
        }

        if buffer.len() != num_blocks as usize {
            return Err(format!(
                "Invalid buffer size: buffer.len={}, num_blocks={}",
                buffer.len(),
                num_blocks
            ));
        }

        let mut index = lba as usize;
        for block in buffer {
            self.data.0[index] = block;
            index += 1;
        }
        Ok(())
    }
~~~~

_write_ method는 _lba_에서부터 _num_blocks_ 개수 만큼의 block을 쓰는데, 이 block들은 _DataBlock_ vector인 _buffer_에 저장된 데이터를 이용해 채워집니다.

_write_ method의 동작은 다음과 같습니다. 

1. _lba_와 _num_blocks_가 범위를 벗어나는지 확인합니다. device의 block 범위 내에서만 쓰기 작업을 수행할 수 있기 때문입니다. (out of range error)

2. _buffer_의 길이가 _num_blocks_와 일치하는지 확인합니다.

3. _lba_에서부터 _num_blocks_ 개수 만큼의 블록을 _buffer_를 이용해 채웁니다.

_write_ method의 반환값은 Result<(), String>로, write 동작이 성공하면 Ok(())를 반환하고, 에러가 발생할 경우 특정 메시지와 함께 Err 값을 반환합니다. 

# fn read

~~~~
fn read(&mut self, lba: u64, num_blocks: u64) -> Result<Vec<DataBlock>, String> {
        if !self.is_valid_range(lba, num_blocks) {
            return Err(format!(
                "Invalid range: lba={}, num_blocks={}",
                lba, num_blocks
            ));
        }

        let mut read_data = Vec::new();
        let mut index = lba as usize;
        for _ in 0..num_blocks {
            read_data.push(self.data.0[index]);
            index += 1;
        }

        Ok(read_data)
    }
~~~~

이 method는 block device에서 지정된 LBA(Logical Block Address)부터, block 수 만큼을 읽어와서 그 block들의 데이터를 반환합니다.

_read_ method의 동작은 다음과 같습니다.

1. _lba_와 _num_blocks_가 유효한지 확인합니다. 유효하지 않은 경우, 에러를 반환합니다.

2. 읽은 데이터를 저장할 vector _read_data_를 생성합니다.

3. _lba_부터 _num_blocks_ 만큼의 block을 순회하면서, self.data.0 vector에서 해당 block의 데이터를 읽어와 _read_data_ vector에 push합니다.

4. 읽은 데이터를 반환합니다.


# fn info

~~~~
fn info(&self) -> &DeviceInfo {
        &self.device_info
    }
~~~~

이 method는 device의 정보를 가져옵니다. 

_info_ 메서드는 _device_info_를 반환하는데 (&self.device_info). _DeviceInfo_는 block device의 이름, 크기 등을 저장합니다.


# fn flush

~~~~
fn flush(&mut self) -> Result<(), String> {
        let binding = self.device_info.name();
        let path = Path::new(&binding);
        let mut file = OpenOptions::new()
            .write(true)
            .create(true)
            .open(path)
            .map_err(|e| format!("Failed to open file: {}", e))?;

        // serialize data to file using bincode
        let json = serde_json::to_string(&self.data).map_err(|e| {
            format!(
                "Failed to serialize data to json: {}",
                e.to_string()
            )
        })?;
        file.write_all(json.as_bytes()).map_err(|e| {
            format!(
                "Failed to write data to file: {}",
                e.to_string()
            )
        })?;
        Ok(())
    }
~~~~

_flush_ method는 현재 메모리에 존재하는 data를 file system에 저장하는 method입니다. 

예제의 구현에서는 먼저 해당 device 경로를 _binding_ 변수에 할당합니다.

그런 다음 경로가 존재하지 않으면 파일을 생성합니다. 이후 _serde_json_ 라이브러리를 사용하여 _SimpleFakeDevice_의 _data_ 필드를 JSON 형식으로 serialization합니다.

그리고 이를 파일에 기록합니다.

이 메서드의 반환 값은 Result<(), String> 형태이며, 에러가 발생하면 에러 메시지가 포함된 Err를 반환합니다. 메서드가 성공하면 Ok(())를 반환합니다.


# fn load

~~~~
fn load(&mut self) -> Result<(), String> {
        let binding = self.device_info.name();
        let path = Path::new(&binding);
        let file = OpenOptions::new()
            .read(true)
            .open(path)
            .map_err(|e| format!("Failed to open file: {}", e))?;

        // deserialize data from file
        let json: String = serde_json::from_reader(file).map_err(|e| {
            format!(
                "Failed to deserialize data from json: {}",
                e.to_string()
            )
        })?;
        self.data = serde_json::from_str(&json).map_err(|e| {
            format!(
                "Failed to deserialize data from json: {}",
                e.to_string()
            )
        })?;
        Ok(())
    }
~~~~

_load_ method는 _SimpleFakeDevice_의 데이터를 파일에서 로드하여 가져옵니다. 

로드할 파일은 _DeviceInfo_에 저장된 디바이스 바인딩 경로를 사용하여 엽니다.

파일에서 데이터를 읽어온 후, 해당 데이터를 _SimpleFakeDevice_ 인스턴스의 _data_ 필드에 load합니다.

_load_ 메서드는 파일이 정상적으로 열리지 않는 경우와 파일에서 데이터를 로드하는 도중에 문제가 발생한 경우 에러를 반환합니다.
 
이를 호출하는 곳에서는 에러가 발생한 경우 해당 에러를 처리하도록 해야 합니다.

# Bonus

이 예제에서 좀 더 동작의 최적화 또는 코드의 안정성 향상을 위해 를 할 수 있는 부분들은 어떤 것들이 있을까요?

## 데이터 구조

현재 코드에서는 Data 구조체에 단순히 Vec<DataBlock>을 저장합니다. 

데이터를 좀 더 효율적으로 저장하기 위한 방법은 어떤 것들이 있을까요?

## 파일 I/O

현재 코드에서는 파일을 읽거나 쓸 때, serde_json 라이브러리를 사용하여 JSON 형식으로 직렬화 및 역직렬화를 수행하고 있습니다.

그러나 이러한 방식은 파일 크기가 커질수록 처리 시간이 더욱 길어질 수 있습니다. 대신에, 바이너리 형식으로 데이터를 직렬화하여 파일에 저장하고 읽는 것이 더욱 효율적입니다.

## 에러 처리

현재 코드에서는 에러 처리를 간단하게 구현하고 있습니다.
 
그러나 더욱 세밀하게 예외 처리를 구현하여, 발생 가능한 모든 예외 상황을 처리할 수 있도록 개선할 수 있습니다.

이는 5장 Error Handing in Rust에서 좀 더 자세히 살펴 보겠습니다. 

## trait object 대신 제네릭 사용

현재 코드에서는 BlockDevice trait object를 사용하고 있습니다. 그러나 이는 runtime 다형성을 사용하는 것이기 때문에 성능이 떨어질 수 있습니다.
 
대신, generic을 사용하여 compile-time 다형성을 활용할 수 있습니다. 이를 통해 코드의 성능을 높일 수 있습니다.

# End

Simple Fake Device 구현에 대해서 알아보았습니다. 여기에서 사용한 예제 코드는 기본 동작에 대한 아주 간단한 부분만을 구현한 것으로, 

개인 별 실습을 통해 여러 아이디어를 실제 동작에 적용해서 구현을 좀 더 풍부하게 해 보는 것을 추천합니다. 


