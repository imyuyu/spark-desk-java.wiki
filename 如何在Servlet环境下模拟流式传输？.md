直接上代码:
```java

    @GetMapping("/chat")
    public void chat(HttpServletResponse response) throws Exception{
        response.setContentType("text/html;charset=UTF-8");
        sparkTemplate.chatStreamWithSync("hello!", new ChatListenerStoppable() {
            @Override
            public void onOpen(SparkDeskRequest sparkDeskRequest) {

            }

            @Override
            public void onError(Throwable throwable) {

            }

            @Override
            public void onFinish(StopWatch stopWatch, RespPayload.Usage usage) {

            }

            @Override
            public void onMessage(String message) {
                try {
                    // 每次接收到消息都直接向前端写
                    response.getOutputStream().write(message.getBytes(StandardCharsets.UTF_8));
                    // 下面这句是重点
                    response.getOutputStream().flush();
                } catch (IOException e) {
                    throw new RuntimeException(e);
                }
            }
        });
    }

```