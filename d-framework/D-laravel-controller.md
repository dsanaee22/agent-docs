
- In Controllers , we should use toData to get all Data need for endpoint these data called from request class and already validated
- we should not pass params in side of each i mean ( x->service->y(a,b)) its wrong it should be x->service->y(
    a,
    b
  )
- also functions should not call inside other function if its like this we need to extract that functionfor example this is not good return apiResponse(
  new SpeakConversationDetailResource($this->speakService->showConversation($conversation)),
  ); we need to extract $this->speakService->showConversation($conversation) top
  - Keep related block of data near toghter and write  small comment for them like this : 
  public function checkout(StartSubscriptionCheckoutRequest $request): JsonResponse
    {
        try {
            // Get Checkout Result 
            $result = $this->checkoutService->startCheckout(
                $request->toData(),
            );

            // Return Checkout Result To API
            $checkout = new SubscriptionCheckoutResource($result);
            return apiResponse(
                $checkout,
                'Subscription checkout started.',
            );
        } catch (SubscriptionCheckoutException $e) {
            return errorResponse($e->getMessage(), $e->httpStatus);
        } catch (\Throwable) {
            return errorResponse('An error occurred while starting checkout.', 500);
        }
    }