[IntegerEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		int valueA = 123;
		int valueB = valueA;
		try
		{
			if(checker.isIntegerEquals(this, valueA, valueB))
			{
				failer.failIntegerEquals(this, "valueA", "valueB");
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
		int valueA = 1234;
		int valueB = valueA;
		try
		{
			if(checker.isIntegerEquals(this, valueA, valueB))
			{
				failer.failIntegerEquals(this, "valueA", "valueB", "Extra info goes here");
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
		int valueA = 1234;
		int valueB = 123;
		if(checker.isIntegerEquals(this, valueA, valueB))
		{
			failer.failIntegerEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerEqualsTest.testObjectEqualsFailNoMessage: Integer 'valueA'(123) is equal to Integer 'valueB'(123).*

*IntegerEqualsTest.testObjectEqualsFailMessage: Integer 'valueA'(1234) is equal to Integer 'valueB'(1234). Extra info goes here.*