[UuidLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		UUID valueA = new UUID(0, 123);
		UUID valueB = new UUID(0, 124);
		try
		{
			if(checker.isUuidLess(this, valueA, valueB))
			{
				failer.failUuidLess(this, "valueA", "valueB");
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
	public void testComparableLessFailMessage() {
		UUID valueA = new UUID(0, 123);
		UUID valueB = new UUID(0, 124);
		try
		{
			if(checker.isUuidLess(this, valueA, valueB))
			{
				failer.failUuidLess(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableLessNoFail() {
		UUID valueA = new UUID(0, 124);
		UUID valueB = new UUID(0, 123);
		if(checker.isUuidLess(this, valueA, valueB))
		{
			failer.failUuidLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidLessTest.testComparableLessFailMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007b) is less than UUID 'valueB'(00000000-0000-0000-0000-00000000007c). Extra info goes here.*

*UuidLessTest.testComparableLessFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007b) is less than UUID 'valueB'(00000000-0000-0000-0000-00000000007c).*
