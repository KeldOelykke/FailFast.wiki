[UuidEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		UUID valueA = new UUID(0, 123);
		UUID valueB = valueA;
		try
		{
			if(checker.isUuidEquals(this, valueA, valueB))
			{
				failer.failUuidEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailMessage() {
		UUID valueA = new UUID(0, 1234);
		UUID valueB = valueA;
		try
		{
			if(checker.isUuidEquals(this, valueA, valueB))
			{
				failer.failUuidEquals(this, "valueA", "valueB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectEqualsNoFail() {
		UUID valueA = new UUID(0, 1234);
		UUID valueB = new UUID(0, 123);
		if(checker.isUuidEquals(this, valueA, valueB))
		{
			failer.failUuidEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidEqualsTest.testObjectEqualsFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007b) is equal to UUID 'valueB'(00000000-0000-0000-0000-00000000007b).*

*UuidEqualsTest.testObjectEqualsFailMessage: UUID 'valueA'(00000000-0000-0000-0000-0000000004d2) is equal to UUID 'valueB'(00000000-0000-0000-0000-0000000004d2). Extra info goes here.*
