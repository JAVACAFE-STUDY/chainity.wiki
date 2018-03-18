## ERC20 (Ethereum Request for Comment)
* Ethereum 블록체인에서 스마트 계약에 사용되는 표준 기술.
* Ethereum 블록체인의 주요 토큰은 ERC20과 호환됨.

```
// ----------------------------------------------------------------------------
// ERC20 표준을 충족시키기 위해 필요한 기능 및 이벤트가 선언된 인터페이스 계약
// ----------------------------------------------------------------------------
contract ERC20Interface {
    // 토큰의 총 공급량 반환
    function totalSupply() public constant returns (uint);

    // 주소가 tokenOwner인 다른 계정이 보유하는 토큰 잔액 반환
    function balanceOf(address tokenOwner) public constant returns (uint balance);

    // spender가 인출 가능한 tokenOwner로부터 승인된 토큰의 양을 반환
    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);

    // 내가 직접 to 주소에 tokens만큼 토큰 전송
    function transfer(address to, uint tokens) public returns (bool success);

    // _spender가 나를 대신하여 _value만큼의 토큰을 여러 번 인출할 수 있도록 허용
    function approve(address spender, uint tokens) public returns (bool success);

    // _from 주소에서 _to 주소에 _value 만큼의 토큰을 전송하고 Transfer 이벤트를 발생시킴
    // 스마트 계약서를 통해 나를 대신하여 토큰 전송 (from 계정이 승인해야 함)
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    // 0 값 전송을 포함하여 토큰이 전송될 때 반드시 이벤트 발생시킴
    event Transfer(address indexed from, address indexed to, uint tokens);

    // approve가 호출될 때 반드시 이벤트 발생시킴
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}
```

## Dapp(Decentralized Application)에서 토큰 발행량 설정

ether의 total supply(총 공급량)와 발행 비율은 2014년 presale에 모인 기부금에 의해 결정됨. 결과는 대략 다음과 같음.
* 6천만의 ether가 사전 판매 기부자들에 의해 만들어짐.
* 1,200만 ether(위의 20%)가 개발기금으로 조성되었으며, 나머지는 Ethereum Foundation에 기부됨.
* 광부에 의해 블록 하나당 5개의 ether가 생성됨.(대략 15 초)
* 2-3 ethers are sometimes sent to another miner if they were also able to find a solution but his block wasn't included (called uncle/aunt reward)

Ethereum 플랫폼에서 분산 응용 프로그램을 구동하는 cryptofuel인 Ether(ETH)은 블록 마이닝 프로세스를 통해 일정한 연간 선형 속도로 발행됩니다. 이 비율은 pre-sale에서 구매할 총 ETH 금액의 0.3 배입니다.

> pre-sale: 2주간 2000 ETH 판매

1. price inflation (경제에서 상품과 서비스의 일반적인 가격 수준 상승)
2. monetary inflation (발행 메커니즘으로 인한 경제에서 money supply의 증가)

> **monetary base(본원통화)**    
중앙은행으로부터 풀려나가는 일차적인 화폐 공급    
**money supply(통화공급)**    
특정 시기에 경제에서 사용할 수 있는 화폐 자산의 총량. 선진국에 일반적으로 M1(현금통화+은행의 요구불예금)을 말함

ETH의 발행은 매년 고정 금액이지만, monetary inflation은 일정하지 않습니다. 이 monetary inflation은 매년 감소하여 ETH를 Disinflation 통화(monetary base 관점)로 만듭니다. Disinflation은 시간이 지남에 따라 인플레이션이 줄어드는 특수한 경우입니다.

## Dapp에서 발행한 토큰을 운영하는 방식


## 참고 사이트
* [ERC-20 Token Standard](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md#events)
* [Understanding ERC20](https://coincentral.com/understanding-erc20/)
* [dApp은 토큰인가요? 코인인가요?](http://m.post.naver.com/viewer/postView.nhn?volumeNo=10225115&memberNo=39336576)
* [Create your own crypto-currency](https://www.ethereum.org/token#automatic-selling-and-buying)
* [ether](https://www.ethereum.org/ether)
* [이더리움 발급 모델](https://blog.ethereum.org/2014/04/10/the-issuance-model-in-ethereum/)
* [이더리움 용어 사전](http://ethdocs.org/en/latest/glossary.html)