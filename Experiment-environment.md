
# Experiment environment

- 성능 평가 앞서서 Computer의 사양(Spec) 확인이 요구된다. <br>
- "Computer"는 linux OS가 설치된 Server, Personal computer, Virtual machine, Instance 등을 의미로 정리한다.
- 성능 평가는 "Computer"에서 이루어질 예정이다.
- 성능 평가의 주요 확인 내용은 Computer의 계산 능력이며, 벤치마크 프로그램이 제공하는 도구를 이용하여 측정할 예정이다.

![image](https://user-images.githubusercontent.com/57717799/98338600-c2573d80-204d-11eb-93d2-462e7a838a4e.png)


<br>

## Specification check command

사양을 확인하는 명령어들은 다음과 같다.

### OS

- 시스템의 OS를 확인하는 명령어

```bash
$ uname -a
```

### CPU

- CPU 정보를 확인하는 명령어

```bash
#cpu 코어 갯수 및 정보
$ lscpu

#core별 정보 확인
$ cat /proc/cpuinfo

#cpu 점유율 보기
# load aversage : 부하 평균, 작업의 양
$ uptime
# > 현재시간,시스템 실행시간, 로그인 사용자 수, 사용율(1.0 = 100% ; 1분, 5분, 15분)
# 코어당 실행 수(부하) = load average / 코어의 수
# cf) cpu 4, 30.00 => core당 7.5, 750%이다.
```

### Memory

- Memory 정보를 확인하는 명령어

```bash
#memory 정보
$ lsmem

#memory 용량 
$ free -h
```

### Disk

- 저장 공간의 정보를 확인하는 명령어

```bash
#disk 정보
$ lsblk

#disk 용량
$ df -h
```

### GPU

- GPU(그래픽 카드)의 정보를 확인하는 명령어
- 이 프로젝트에서는 GPU는 고려되지 않는다.

```bash
#GPU 확인
$ lspci | grep -i VGA
$ nvidia-smi --query | fgrep 'Product Name'
$ sudo lshw -C display
```