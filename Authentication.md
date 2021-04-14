### Flow Diagram
![Auth Flow](https://github.com/sinsiway/wiki/blob/main/web_framework/Images/%EC%9D%B8%EC%A6%9D%20%ED%94%8C%EB%A1%9C%EC%9A%B0.png)

### JWT Sample Code
```java
package com.sinsiway.petra.common.service;

import java.util.Date;

import org.springframework.stereotype.Service;

import com.sinsiway.petra.cipher.util.PcaSessionPool;
import com.sinsiway.petra.common.code.ErrorCodes;

import io.jsonwebtoken.Claims;
import io.jsonwebtoken.ExpiredJwtException;
import io.jsonwebtoken.Jws;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.MalformedJwtException;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.SignatureException;
import io.jsonwebtoken.UnsupportedJwtException;

@Service("jwtService")
public class JwtServiceImpl implements JwtService{

	@Override
	public <T> String create(String aud, long minM) {
		long nowM = System.currentTimeMillis();
		
		String jwt = Jwts.builder()
            .setHeaderParam("typ", "JWT")
            .setHeaderParam("alg", "HS256")
            .setIssuer("Sinsiway")
            .setSubject("Petra")
            .setAudience(aud)
//            .setExpiration(new Date(nowM + minM))
            .setIssuedAt(new Date(nowM))
            .signWith(SignatureAlgorithm.HS256, this.generateKey())
            .compact();
		return jwt;
	}


	@Override
	public Object verifyToken(String jwt) {
		 Jws<Claims> claims = null;
		try{
            claims = Jwts.parser().setSigningKey(this.generateKey()).parseClaimsJws(jwt);
        }catch (UnsupportedJwtException e) {	//지원하지 않는 형식
            e.printStackTrace();
            return ErrorCodes.JWT_UNSUPPORTED;
        }catch(ExpiredJwtException e) {			//유효기간 만료
        	e.printStackTrace();
            return ErrorCodes.JWT_EXPIRED;
        }catch(MalformedJwtException  e) {		//올바르지 못한 구성
        	e.printStackTrace();
            return ErrorCodes.JWT_MALFORMED;
        }catch(SignatureException  e) {			// 비밀키가 다름
        	e.printStackTrace();
            return ErrorCodes.JWT_SIGNATURE;
        }
		
		return claims;
	}
	
	@Override
	public byte[] generateKey() {
		byte[] key = null;
        try {
        	String str = new String(PcaSessionPool.getSession().getKey());
//        	System.out.println("### keyStr : "+str);
        	key = str.getBytes("UTF-8");
        } catch (Exception e) {
            e.printStackTrace();
        }
         
        return key;
	}
}

```