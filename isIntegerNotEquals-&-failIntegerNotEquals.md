[IntegerNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		int valueA = 123;
		int valueB = 1234;
		try
		{
			if(checker.isIntegerNotEquals(this, valueA, valueB))
			{
				failer.failIntegerNotEquals(this, "valueA", "valueB");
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
		int valueA = 1234;
		int valueB = 123;
		try
		{
			if(checker.isIntegerNotEquals(this, valueA, valueB))
			{
				failer.failIntegerNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
		int valueA = 1234;
		int valueB = valueA;
		if(checker.isIntegerNotEquals(this, valueA, valueB))
		{
			failer.failIntegerNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerNotEqualsTest.testObjectNotEqualsFailNoMessage: Integer 'valueA'(123) is NOT equal to Integer 'valueB'(1234).*

*IntegerNotEqualsTest.testObjectNotEqualsFailMessage: Integer 'valueA'(1234) is NOT equal to Integer 'valueB'(123). Extra info goes here.*