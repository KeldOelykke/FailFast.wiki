[UuidNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		UUID valueA = new UUID(0, 123);
		UUID valueB = new UUID(0, 1234);
		try
		{
			if(checker.isUuidNotEquals(this, valueA, valueB))
			{
				failer.failUuidNotEquals(this, "valueA", "valueB");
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
	public void testObjectNotEqualsFailMessage() {
		UUID valueA = new UUID(0, 1234);
		UUID valueB = new UUID(0, 123);
		try
		{
			if(checker.isUuidNotEquals(this, valueA, valueB))
			{
				failer.failUuidNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testObjectNotEqualsNoFail() {
		UUID valueA = new UUID(0, 1234);
		UUID valueB = valueA;
		if(checker.isUuidNotEquals(this, valueA, valueB))
		{
			failer.failUuidNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidNotEqualsTest.testObjectNotEqualsFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007b) is NOT equal to UUID 'valueB'(00000000-0000-0000-0000-0000000004d2).*

*UuidNotEqualsTest.testObjectNotEqualsFailMessage: UUID 'valueA'(00000000-0000-0000-0000-0000000004d2) is NOT equal to UUID 'valueB'(00000000-0000-0000-0000-00000000007b). Extra info goes here.*
