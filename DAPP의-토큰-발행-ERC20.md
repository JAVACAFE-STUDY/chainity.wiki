## ERC20 (Ethereum Request for Comment)

Ethereum 블록체인에서 스마트 계약에 사용되는 기술 표준으로, Ethereum 블록 체인의 주요 토큰은 ERC20과 호환됩니다.

다음은 ERC20 표준을 충족시키기 위해 필요한 기능 및 이벤트를 선언하는 인터페이스 계약입니다.

```
// ----------------------------------------------------------------------------
// ERC Token Standard #20 Interface
// https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20-token-standard.md
// ----------------------------------------------------------------------------
contract ERC20Interface {
    /**
     *
     * @return 총 토큰 공급량 반환
     */
    function totalSupply() public constant returns (uint);

    /**
     * okenOwner 주소가 보유하는 토큰의 양
     * @param tokenOwner
     * @return
     */
    function balanceOf(address tokenOwner) public constant returns (uint balance);

    /**
     * okenOwner가 spender로부터 인출할 수 있는 금액을 반환
     * @param tokenOwner
     * @param spender
     * @return
     */
    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);

    /**
     * 지갑의 소유자의 토큰 전송
     * @param to 토큰을 보낼 주소
     * @param tokens 토큰
     * @return 전송 성공 여부
     */
    function transfer(address to, uint tokens) public returns (bool success);

    /**
     * 
     * @param spender
     * @param tokens
     * @return
     */
    function approve(address spender, uint tokens) public returns (bool success);

    /**
     * 
     * @param from
     * @param to
     * @param tokens
     * @return
     */
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    /**
     * 
     * @param indexed
     * @param indexed
     * @param tokens
     * @return
     */
    event Transfer(address indexed from, address indexed to, uint tokens);

    /**
     * 
     * @param indexed
     * @param indexed
     * @param tokens
     * @return
     */
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}
```

## Dapp에서 토큰 발행량 설정 (무엇을 기준으로 얼마나?)

## Dapp에서 발행한 토큰을 운영하는 방식