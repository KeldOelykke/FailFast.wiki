[UuidGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		UUID valueA = new UUID(0, 125);
		UUID valueB = new UUID(0, 124);
		try
		{
			if(checker.isUuidGreater(this, valueA, valueB))
			{
				failer.failUuidGreater(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		UUID valueA = new UUID(0, 125);
		UUID valueB = new UUID(0, 124);
		try
		{
			if(checker.isUuidGreater(this, valueA, valueB))
			{
				failer.failUuidGreater(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterNoFail() {
		UUID valueA = new UUID(0, 122);
		UUID valueB = new UUID(0, 123);
		if(checker.isUuidGreater(this, valueA, valueB))
		{
			failer.failUuidGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidGreaterTest.testComparableGreaterFailMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007d) is greater than UUID 'valueB'(00000000-0000-0000-0000-00000000007c). Extra info goes here.*

*UuidGreaterTest.testComparableGreaterFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007d) is greater than UUID 'valueB'(00000000-0000-0000-0000-00000000007c).*
