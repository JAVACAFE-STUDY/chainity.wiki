## ERC20 (Ethereum Request for Comment)

Ethereum 블록체인에서 스마트 계약에 사용되는 기술 표준으로, Ethereum 블록 체인의 주요 토큰은 ERC20과 호환됩니다.

다음은 ERC20 표준을 충족시키기 위해 필요한 기능 및 이벤트를 선언하는 인터페이스 계약입니다.

```
// ----------------------------------------------------------------------------
// ERC Token Standard #20 Interface
// https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20-token-standard.md
// ----------------------------------------------------------------------------
contract ERC20Interface {
    // 총 토큰 공급량 반환
    function totalSupply() public constant returns (uint);
    // tokenOwner 주소가 보유하는 토큰의 양 반환
    function balanceOf(address tokenOwner) public constant returns (uint balance);
    // spender가 tokenOwner로부터 인출할 수 있는 금액을 반환
    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);
    // 지갑의 소유자가 직접 주소 to에 tokens 토큰 전송
    function transfer(address to, uint tokens) public returns (bool success);
    // _spender가 지갑 소유자를 대신하여 _value만큼의 토큰을 여러 번 인출할 수 있도록 허용
    function approve(address spender, uint tokens) public returns (bool success);
    // 스마트 계약서를 통해 지갑 소유자를 대신하여 from 주소에서 to로 tokens만큼의 토큰 전송
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    // 0 값 전송을 포함하여 토큰이 전송될 때 반드시 트리거
    event Transfer(address indexed from, address indexed to, uint tokens);
    // approve가 성공적으로 호출되면 반드시 트리
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}
```

## Dapp에서 토큰 발행량 설정 (무엇을 기준으로 얼마나?)

## Dapp에서 발행한 토큰을 운영하는 방식