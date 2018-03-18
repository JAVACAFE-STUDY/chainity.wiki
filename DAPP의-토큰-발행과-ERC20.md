## ERC20 (Ethereum Request for Comment)
* Ethereum 블록체인에서 스마트 계약에 사용되는 표준 기술.
* Ethereum 블록체인의 주요 토큰은 ERC20과 호환됨.

```
// ----------------------------------------------------------------------------
// ERC20 표준을 충족시키기 위해 필요한 기능 및 이벤트가 선언된 인터페이스 계약
// ----------------------------------------------------------------------------
contract ERC20Interface {
    // 총 토큰 공급량 반환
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
 (무엇을 기준으로 얼마나?)

## Dapp에서 발행한 토큰을 운영하는 방식


## 참고 사이트
* [ERC-20 Token Standard](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md#events)
* [Understanding ERC20](https://coincentral.com/understanding-erc20/)
* [dApp은 토큰인가요? 코인인가요?](http://m.post.naver.com/viewer/postView.nhn?volumeNo=10225115&memberNo=39336576)
* [Create your own crypto-currency](https://www.ethereum.org/token#automatic-selling-and-buying)
* [ether](https://www.ethereum.org/ether)
* [이더리움 발급 모델](https://blog.ethereum.org/2014/04/10/the-issuance-model-in-ethereum/)